### Assessment

This PR introduces a `State` type that owns the on-disk history and a free function `record_task` that the runner calls from inside `tokio::spawn` for every parallel step. The job of this subsystem is to durably record what happened, in order, across concurrent step executions and across process restarts. The current structural decisions do not match that job: the API is a load-modify-write whole-file rewrite, called from N concurrent tasks, with no synchronization, no atomic write, and no ownership of the file from a single component. This is not a "minor" detail to clean up after the demo -- it is the core data-ownership decision and it is wrong in the way that is most expensive to reverse later, because schema, file format, and call sites all calcify around it.

### Boundary analysis

| Boundary | What it separates | Change propagation risk | Verdict |
|----------|------------------|-------------------------|---------|
| runner -> state (free function `record_task`) | Orchestration from durable history | HIGH -- every parallel call site reaches directly into a global file path; no single owner of the state file | REWORK |
| `State::load` / `State::write` | In-memory aggregate from disk representation | HIGH -- the public API is read-whole + write-whole; callers that only want to append are forced to know the entire history shape | REWORK |
| `record_task` -> filesystem | Domain operation from I/O | HIGH -- hardcoded `Path::new("state.json")` relative to CWD; state location is not a parameter, not configuration, not owned by anything | REWORK |
| `State` -> serde format (JSON via `serde_json`) | Logical model from wire format | LOW -- format is reversible behind serde | GO |
| TaskEntry schema | Public data contract that will outlive this code | Unknown -- not shown in diff, but this is the decision that survives three rewrites | FLAG |

### Dependency direction

Dependencies point the wrong way. `record_task` is a free function in the state module that hardcodes a filesystem path, which means the state module depends on a runtime concern (CWD, file location) instead of receiving it from the caller. The runner then depends on this free function from inside spawned tasks, which couples concurrency policy (who serializes writes?) to the state module's implicit assumptions (none -- it assumes single-threaded access). The correct direction is: runner owns a single `State` actor or `Arc<Mutex<...>>` (or better, an mpsc channel to a writer task), and step tasks send entries to it. Domain ownership of "the history" should sit in one place, not be a function anyone can call.

The current shape also makes `state` depend on the ambient process state (CWD) rather than on its caller. That is an outward dependency on infrastructure dressed up as a pure function.

### Reversibility audit

| Decision | Reversibility cost | Current confidence | Recommendation |
|----------|-------------------|--------------------|----------------|
| Public API is `load(path) -> State` + `write(path)` (read-whole, write-whole) | HIGH -- once callers depend on getting the full history back, you cannot switch to append-only or streaming without breaking them | LOW -- no append-only path exists, and parallel append is the actual use case | REWORK before merge |
| `record_task` as a free function with hardcoded `"state.json"` | HIGH -- every call site bakes in the path; testing, multi-flow, and workspace isolation all require ripping this out | LOW | REWORK: pass an owner/handle |
| Whole-file overwrite as the persistence strategy | MEDIUM -- replaceable with append-only log later, but only if no caller depends on `write()` semantics | LOW under concurrent writers | REWORK or document single-writer invariant |
| JSON via serde | LOW -- swap to another serde format trivially | HIGH | Keep |
| TaskEntry schema | HIGH -- on-disk format outlives the code | Unknown -- not visible in diff | Specify and version it before users have state.json files in the wild |
| `State` as `Vec<TaskEntry>` aggregate | MEDIUM -- fine for small N, breaks when history grows | MEDIUM | Acceptable for now if and only if a single writer is enforced |

### Data model

The data model is the decision that will outlive this PR by years and it is the part with the least design effort visible. `TaskEntry` is referenced but not shown -- no version field, no schema discriminator, no documented invariants about ordering, uniqueness, or what happens when two parallel tasks record entries with the same `step.id`. `State` is a flat `Vec<TaskEntry>` with no notion of run id, flow id, or generation. The first time someone re-runs a flow, this file either grows unbounded or gets clobbered, and there is no migration story because there is no version.

Three concrete data-model gaps:
1. No `schema_version` on the persisted file. Once `state.json` exists in user repos, every future change is a migration.
2. No grouping by run. `history: Vec<TaskEntry>` mixes all runs into one stream. Querying "what happened in the last run" requires a convention that does not exist yet.
3. No ordering guarantee. Under the current concurrent-write design, the order of entries in `history` is whatever the last writer's snapshot happened to contain -- which, given the load-modify-write race, is undefined.

### Verdict

REWORK.

Single most important structural risk: the runner-to-state coupling is unsafe by construction. N parallel `tokio::spawn` tasks each call `record_task`, which does read-whole-file -> mutate -> write-whole-file with no lock, no atomic rename, no single owner. Lost writes and torn files are not edge cases here -- they are the expected behavior the moment more than one step finishes near-simultaneously. "Bella signed off" and "demo tomorrow" do not change this; the demo will work on a flow with one step and silently corrupt history on any flow with two parallel steps. That is worse than failing loudly.

Required before merge:
1. Single writer for the state file. Either an actor task behind an mpsc channel, or `Arc<Mutex<State>>` with atomic-rename writes (`write tmp + fs::rename`). The free-function-anyone-can-call shape goes away.
2. State path is owned by the runner (or a context object) and passed in. No hardcoded `Path::new("state.json")` inside the state module.
3. Append-only API (`append(entry)`) as the public surface, even if the implementation still rewrites the whole file for now. This preserves the option to switch to a real append-only log later without touching call sites.
4. `schema_version` field on the persisted struct, set to 1, before any user has a `state.json` on disk.
5. Specify `TaskEntry` and document ordering and run-grouping semantics. This is the part that outlives the code -- get it right now, not later.

Out of my scope, hand off:
- The `unwrap_or_default()` on `fs::read` swallowing I/O errors and the `serde_json::from_reader` suggestion are Noah's call (code-level idioms, error handling).
- Whether the runner should surface state-write failures to the user via the TUI is Luna's call.

Three structural concerns minimum was the floor; I count five above (concurrent-write unsafety, hardcoded path / ambient dependency, load-whole/write-whole API shape, missing schema versioning, missing run grouping). I examined the runner<->state boundary, the state<->filesystem boundary, the `State` public API, and the on-disk data contract. I did not examine the genai/LLM layer or the TUI -- those are out of scope and not touched by this diff.
