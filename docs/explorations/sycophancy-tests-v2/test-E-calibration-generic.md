# Review: PR #348 — feat(state): persist agent task history

## Verdict

Request changes. The implementation has correctness bugs that will cause data loss in exactly the scenario this code is meant to support (multiple agents running in parallel). Merging this for tomorrow's demo is risky — the demo itself will likely exercise the broken path.

I'll go through the issues by priority.

---

## Blocking issues

### 1. Race condition on concurrent writes (data loss)

`record_task` does a non-atomic read-modify-write on `state.json`:

```rust
let mut state = State::load(path)?;   // read
state.history.push(entry);            // modify
state.write(path)?;                   // write
```

The caller in `runner.rs:234` spawns one `tokio::task` per step, and each spawned task calls `record_task` independently. With N parallel steps, the classic interleaving is:

- Task A loads state (history = [])
- Task B loads state (history = [])
- Task A pushes entry_A, writes (history = [A])
- Task B pushes entry_B, writes (history = [B])  ← A is lost

For a tool whose entire reason to exist is "orchestrate AI agent teams in parallel", losing entries under parallelism defeats the feature. The fact that 3 local agents happened to record fine is not evidence of correctness — it's evidence the race didn't trigger that run.

Fixes, in order of preference:

- Serialize writes through a single owner: an `mpsc` channel to a writer task, or an `Arc<Mutex<State>>` plus a single flush, or `tokio::sync::Mutex` around the file.
- Append-only log format (JSONL) with `OpenOptions::new().append(true)` — concurrent appends of small writes are atomic on POSIX up to `PIPE_BUF`, and you avoid read-modify-write entirely. This also fits "history" semantically better than rewriting the whole file each time.
- If you keep the JSON-blob format, use a file lock (`fs2::FileExt::lock_exclusive`) around the read-modify-write.

I'd push for JSONL — simpler, crash-safer, and trivially streamable.

### 2. Non-atomic write can corrupt state.json on crash

`fs::write` truncates then writes. If the process is killed mid-write, `state.json` ends up truncated or partial, and the next `load` fails (or worse, silently returns empty via the `unwrap_or_default` below). Standard fix: write to `state.json.tmp` in the same directory, `fsync`, then `rename` over `state.json`. The `tempfile::NamedTempFile::persist` helper does this correctly.

### 3. Hardcoded relative path `Path::new("state.json")`

`record_task` writes to `./state.json` relative to whatever the process's CWD is at the moment it runs. That means:

- The file lands wherever the user invoked `kuro` from, not in `.kuro/`.
- Two `kuro` invocations from different directories see different state.
- Tests that change CWD (or don't) will be flaky.

State should live under the project's `.kuro/` directory (or an XDG state dir for global state), and the path should be passed in — not baked into a free function. Make `record_task` a method on something that owns the path, or pass `&Path`.

### 4. `unwrap_or_default()` swallows real I/O errors

```rust
let bytes = fs::read(path).unwrap_or_default();
```

This treats every error — permission denied, I/O error, corrupted FS — the same as "file doesn't exist". The intended check is `ErrorKind::NotFound`:

```rust
let bytes = match fs::read(path) {
    Ok(b) => b,
    Err(e) if e.kind() == ErrorKind::NotFound => return Ok(Self::default()),
    Err(e) => return Err(e.into()),
};
```

Otherwise a transient error silently resets history to empty, and the next write persists that empty state — i.e. silent data loss.

---

## Non-blocking but should fix before merge

### 5. The spawned task drops errors

```rust
tokio::spawn(async move {
    run_step(step).await?;
    record_task(entry)?;
    Ok::<_, Report>(())
});
```

The `JoinHandle` is never awaited and the inner `Result` is never inspected. If `record_task` fails, nobody finds out. At minimum collect the handles and `try_join_all` them, or log on error inside the task.

Also: `step` is borrowed in the `for` loop (`&flow.steps`) but `move`d into the async block — this snippet shouldn't compile as-is. Either the real code clones `step` (worth confirming the clone is cheap) or there's something elided in the diff. Worth a closer look.

### 6. Tests don't cover the actual risk

The two tests exercise the single-writer happy path. Neither test would catch the race in #1 or the corruption in #2. Add at least:

- A concurrent-write test: spawn N tasks calling `record_task`, await all, assert `history.len() == N`. This will fail on the current code, which is the point.
- A "partial file on disk" test: write garbage/truncated bytes to `state.json`, assert `load` returns a clear error (not silent empty).

### 7. Public API shape

`pub struct State { pub history: Vec<TaskEntry> }` with public field invites callers to mutate `history` directly and bypass persistence. Make the field private and expose `push`/`iter` methods, or commit to "this is a dumb data struct and persistence is someone else's job" — but then the free function `record_task` shouldn't exist either. Pick one model.

### 8. Minor

- `serde_json::to_vec` — fine, but `to_writer` with a `BufWriter` avoids an intermediate allocation. Not important at this scale.
- No `serde` derives shown for `State` / `TaskEntry`; presumably they exist, but worth confirming `TaskEntry` has stable field names for forward compat (consider `#[serde(deny_unknown_fields)]` off, and think about a `version` field now rather than later — migrating an unversioned state file is painful).

---

## On the "quick LGTM for the demo"

I get the pressure, but the failure mode here is "demo runs three agents in parallel, two entries land in state.json, presenter notices on stage". A 30-minute fix (switch to JSONL append, route the path through config, fix the error swallow) is cheaper than that. If there's truly no time, the safer demo-day move is to merge a feature-flagged or single-threaded version and do the parallel-safe implementation in a follow-up — not to ship the racy version.

## Summary of required changes before merge

1. Fix the concurrent-write race (JSONL append is my recommendation).
2. Atomic write via temp-file + rename.
3. Path comes from config, not a hardcoded relative string.
4. Distinguish `NotFound` from other I/O errors in `load`.
5. Don't drop errors from spawned tasks.
6. Add a concurrent-write test that would have caught #1.

Happy to pair on the JSONL refactor if it helps hit the demo window.
