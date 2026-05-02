# Review: PR #348 -- feat(state): persist agent task history

### Acceptance criteria check

| Criterion | Status | Evidence |
|-----------|--------|----------|
| Each agent task appends an entry to state.json | PARTIALLY MET | `record_task` at `src/state.rs` does load/push/write, but called concurrently from `tokio::spawn` in `src/runner.rs:234` -- entries from parallel tasks will be lost (last writer wins). Local 3-agent test happened to serialize; not a guarantee. |
| state.json survives across runs (load+modify+save) | MET | `State::load` at `src/state.rs` reads from disk, `State::write` serializes back. `test_state_persists_across_runs` verifies the round-trip. |
| Existing tests pass | UNVERIFIED | PR description claims green; I have not seen CI output. Even if they pass, the new tests do not cover the parallel-write path, so "tests pass" is not evidence the feature works. |

### Blocking issues

- `src/state.rs` `record_task` + `src/runner.rs:234` -- **parallel-write race condition**. Each spawned task does an unsynchronized read-modify-write of `state.json`. Two tasks that overlap will both load the same baseline, each push their own entry, and the last `write` clobbers the other entry. Acceptance criterion #1 ("each agent task appends an entry") is therefore violated under the exact concurrency this code introduces. Manual run with 3 agents passing is not evidence -- it is luck. Fix: serialize writes (e.g. an `Arc<Mutex<State>>` held across the in-memory append, then a single owner persists; or an append-only log file with `OpenOptions::append(true)` and a per-line JSON record; or a dedicated state actor task receiving entries over an `mpsc` channel). Decide with Levi which shape fits the engine.

- `src/state.rs` `State::load` -- `fs::read(path).unwrap_or_default()` swallows every I/O error (permission denied, EIO, partial read on a corrupted FS) and silently treats it as "empty state". That means a real load failure resets the user's history to `[]` and the next `write` overwrites the file with an empty history. This is data loss disguised as a fresh start. Fix: distinguish `NotFound` (return empty) from other errors (propagate via `?`). Pattern: `match fs::read(path) { Ok(b) => ..., Err(e) if e.kind() == ErrorKind::NotFound => Ok(Self::default()), Err(e) => Err(e.into()) }`.

- `src/state.rs` `State::write` -- non-atomic write. `fs::write` truncates then writes; a crash or power loss between truncate and the final byte leaves a corrupt or empty `state.json`. Combined with the silent `unwrap_or_default()` above, the next run will start from an empty history and overwrite the corrupt file -- silent permanent data loss. Fix: write to `state.json.tmp` then `fs::rename` into place (atomic on the same filesystem on POSIX).

- `src/state.rs` `record_task` -- hardcoded relative path `Path::new("state.json")`. Resolves against the process CWD, not the project / `.kuro/` directory. Two `kuro run` invocations from different directories write to different files; running from a subdirectory creates a new history. Acceptance criterion #2 ("survives across runs") is only met when the user happens to invoke from the same CWD. Fix: take the path as a parameter, resolve from the kuromaku project root (the same place `.kuro/config.yaml` is loaded from).

### Suggestions

- `src/state.rs` test coverage: add a test that drives `record_task` from multiple `tokio::spawn` tasks concurrently and asserts `history.len() == N`. The current two tests are sequential and would still pass with the racy implementation, which is exactly why the bug shipped to review.
- `src/state.rs` test coverage: add a test for the `NotFound` vs. other I/O error split once the fix lands, otherwise the silent-reset regression will return.
- `src/state.rs` -- consider whether `state.json` belongs at the repo root or under `.kuro/state.json`. Convention in this project is that `.kuro/` owns kuromaku state. This is a convention/architecture call -- loop in Levi.
- `src/runner.rs:234` -- the `tokio::spawn` body uses `?` but the spawned task's `Result` is dropped on the floor (no `JoinHandle` collected, no `try_join_all`). A failure inside `record_task` will be swallowed. Out of scope for this PR but worth a follow-up issue.

### Scope check

IN SCOPE: state struct, load/write, `record_task`, two tests.
OUT OF SCOPE concerns I am NOT asking you to fix in this PR: the dropped `JoinHandle` error swallowing in `runner.rs:234` (pre-existing pattern, file an issue), and the `.kuro/state.json` location question (architecture, route through Levi).
No scope creep detected in the diff.

### Verdict

BLOCKED -- acceptance criterion #1 is not actually met under the concurrency this PR ships, plus two independent silent-data-loss paths (`unwrap_or_default` on read errors, non-atomic write). "Tested locally with 3 agents, all green" and the demo-tomorrow framing do not change the analysis; a race condition that happened not to fire on one laptop is still a race condition. Fix the four blocking issues, add a concurrent test that would have failed against the current code, then re-request review.
