---
name: wiredag
description: Build, run, fork, and audit polyglot layered experiment DAGs with content-addressable caching, Apache Arrow columnar dataflow, and 4-layer data-leakage & cross-language contract diagnostics.
---

# WireDag Agent Skill

Use WireDag MCP tools whenever the user wants to design, inspect, debug, optimize, or modularize multi-step data / search / ML / polyglot experiment pipelines (`*.wiredag.yaml`).

## Low-Token Progressive Inspection Rules

1. **Never dump 100+ module sources at once**: Always start with `wiredag_inspect_dag(depth=1)` to inspect top-level stage groups, colored execution states (`SUCCEEDED`, `CACHED`, `FAILED`, `STALE`), and runtime share. Drill into a specific group only when needed via `wiredag_inspect_dag(groupId="...")`.
2. **Progressive module cards**: Use `wiredag_search` for L0 one-line discovery (`~50` tokens per hit), then call `wiredag_module_card(moduleId)` only on selected modules to inspect L1 assumptions, score polarity, column schema, and `sample_io`.

## Five Standard Workflows

### 1. Create or Package a New Polyglot Module
1. Call `wiredag_pack_init` to scaffold `./local_modules/<name>/` for the target driver (`python-uv`, `duckdb-sql`, `cpp-cmake`, `rust-cargo`, `go`, `bun`, `shell`). It refuses when that directory already exists; pick another name, and pass `overwrite: true` only when the user wants the existing module replaced.
2. Implement the core logic reading `$WIREDAG_IO_MANIFEST` (`import wiredag_io as wio` in Python, SQL table `"<port>"` in `duckdb-sql`, or `$WIREDAG_ARROW_CLI` in native/shell) and document L1 preconditions, `polarity` (`higher_is_better` vs `lower_is_better`), `role`, and edge cases in `module.yaml` + `MODULE.md`.
3. Call `wiredag_smoke_test` to verify execution on 5 real sample rows and persist `sample_io/sample.json`. It also compares the output with the columns `module.yaml` declares; when `ok` is false, fix every entry in `contractViolations` (in the code or in the contract) before wiring the module in.
4. Declare what the cache cannot see. If the module reads a file or directory outside `$WIREDAG_IO_MANIFEST`, list it under `externalInputs.files` (workspace-relative or absolute; `{{param}}` takes a parameter value). If an environment variable changes its result, list the name under `externalInputs.env`. If the output is not a function of the inputs (clock, unseeded randomness, network), set `deterministic: false` so it runs every time.

### 2. Fork & Optimize an Existing Module with 1-Second CAS A/B Diff
1. Call `wiredag_fork(moduleId, localName)` to unpack the module into `./local_modules/<localName>/` with `forkedFrom` lineage. Like `wiredag_pack_init`, it refuses to replace an existing local module unless you pass `overwrite: true`.
2. Edit the algorithm or rewrite a slow Python hotspot into C++/Rust/Go.
3. Call `wiredag_replay_diff(nodeId)` to mount upstream CAS artifacts read-only in `< 1s` and verify row count, null delta, mean/median shift, and `maxAbsDiff` against the baseline output before resuming downstream execution.

### 3. Diagnose Data Leakage, Polarity Inversion & Cross-Language Overflow
1. Call `wiredag_diagnose` to run deterministic Layer 1–3 static analysis (`NUMERIC_OVERFLOW_RISK`, `PRE_SPLIT_GLOBAL_FIT_LEAKAGE`, `UNGROUPED_ENTITY_SPLIT`, `TEMPORAL_JOIN_FUTURE_LEAKAGE`, `POLARITY_CONFLICT`, `OPT_FILTER_PUSHDOWN`). After a run it also reports what was measured on real output: `RUNTIME_SPLIT_ENTITY_OVERLAP` and `RUNTIME_SPLIT_ROW_OVERLAP` mean a splitter put the same entity or row on both the training and the evaluation side, whatever its `group_by` says.
2. Read the `leakage` checklist in the answer. `pass` and `fail` were decided by the tool. `not_checked` was not: `split_overlap_measured` needs one run of the splitter, while `test_set_reuse` (the evaluation set steering tuning or model choice) and `illegitimate_features` (a feature unavailable at prediction time, or a stand-in for the label) are yours to check. Zero errors does not cover them; say so to the user.
3. Review any returned `agentReviewPairs` against each module's `wiredag_module_card` for natural-language assumption mismatches.
4. Submit non-destructive refactoring proposals via `wiredag_propose_patch` so the user can review the dashed Ghost Diff on canvas and accept in one click.

### 4. Heal Red `FAILED` Nodes Without Re-running Completed Upstream
1. Call `wiredag_failure_context(nodeId)` to fetch the error traceback, source directory, and suspect/null/outlier row slices from upstream CAS inputs.
2. Fix the bug, verify with `wiredag_replay_diff(nodeId)`, and call `wiredag_run` — upstream `CACHED` nodes skip in `0.0s` and Early Cutoff stops redundant downstream recomputation automatically. If `wiredag_run` returns `status: "running"` (runs longer than `waitSeconds`, default `25s`), poll with `wiredag_run_status({ runId, waitSeconds: 10 })` (or pass `cancel: true` to stop it) instead of starting a duplicate run.
3. An error starting with `CONTRACT_VIOLATION` means the module ran but wrote something other than what its `module.yaml` declares (a missing column, a wrong type, a null in a `nullable: false` column). Nothing was cached and nothing downstream ran. Decide which side is wrong, the code or the contract, and change that one.

### 5. Explain a Rerun, Force One, and Lock Shared Modules
1. When a node ran although the user expected a cache hit, read its `why` in `wiredag_inspect_dag`: it names the part of the cache key that changed (`code`, `params: k`, `inputs: predictions`, `toolchain: python 3.11 … → python 3.12 …`, `external files: data/qrels.tsv`, `env: MODEL`) or says `first run`, `forced`, `declared nondeterministic`, `previous attempt did not succeed`, `cache evicted`. Report that instead of guessing.
2. `wiredag_run({ force: true })` executes every node of the run without consulting the cache. Use it only when the user asks for a clean run; a stale cache hit means an undeclared `externalInputs` entry, which is the thing to fix.
3. `wiredag_lock` keeps `<name>.wiredag.lock` next to the experiment: the exact content and contract of every shared (tap) module it uses. `mode: "check"` reports, `"pin"` locks modules not locked yet, `"upgrade"` also accepts modules whose content changed. Pin after the experiment first runs green and tell the user to commit the lockfile. Modules under `./local_modules` are never locked.
4. `MODULE_LOCK_DRIFT` in `wiredag_diagnose` means a tap module is no longer what was locked. A warning is an implementation change or a compatible contract change; an error is a breaking contract change (a removed port or column, a changed type or polarity). Show the user what changed and run `wiredag_lock({ mode: "upgrade" })` only once they accept it.

## Local Canvas & MCP Setup

The local WireDag `stdio` MCP server (`wiredag_inspect_dag`, `wiredag_search`, `wiredag_module_card`, `wiredag_pack_init`, `wiredag_smoke_test`, `wiredag_fork`, `wiredag_replay_diff`, `wiredag_diagnose`, `wiredag_propose_patch`, `wiredag_failure_context`, `wiredag_run`, `wiredag_run_status`, `wiredag_lock`, `wiredag_open`) and the interactive experiment DAG canvas ship via `wiredag-mcp` on npm and inside `packages/claude-mod`.

- **Claude Code / Cursor**: run `npx -y wiredag-mcp@latest install --claude` (or `--cursor`) in your workspace, or load `packages/claude-mod` with `claude --plugin-dir`.
- **Any other MCP client**: add a `stdio` server with command `npx` and arguments `["-y", "wiredag-mcp@latest", "mcp"]`.
- **Browser canvas**: `npx -y wiredag-mcp@latest serve` prints and opens the local canvas URL (with a session token).

WireDag needs Node.js 22.13 or newer (it uses the built-in `node:sqlite`). Experiment files must be `*.wiredag.yaml` files inside the workspace.
