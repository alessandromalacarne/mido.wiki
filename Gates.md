# Gates

Six gates, one order, one vocabulary. The defaults below come from the embedded
rust baseline (`src/lang/rust/defaults.toml`); a repo's `.mido.toml` overrides
them key by key ([[Configuration]]).

| # | Gate | Enforces | Tooling |
|---|------|----------|---------|
| 1 | `syntax` | formatter, linter, type checker pass on the changed files | `cargo fmt --check`, `cargo clippy … -D warnings`, `cargo check` |
| 2 | `size` | file LOC, function LOC, cyclomatic complexity, nesting depth | `tokei` + `rust-code-analysis` |
| 3 | `analysis` | maintainability index floor, cognitive complexity ceiling | `rust-code-analysis` |
| 4 | `tests` | the test command passes | `cargo test` |
| 5 | `coverage` | changed-file line coverage, total coverage drop vs a baseline | `cargo llvm-cov` (lcov) |
| 6 | `mutation` | percentage of mutants killed in the changed code | `cargo-mutants` |

The default order is the ladder order. With `--gate`, the selected subset runs
in the order given ([[CLI]]).

## Statuses

Every gate line reports one of four statuses:

| Status | Glyph | Meaning | Exit effect |
|--------|-------|---------|-------------|
| `PASS` | `✓` | the gate ran and its contract held | — |
| `FAIL` | `✗` | the gate ran and its contract broke | `1` |
| `INCOMPLETE` | `!` | the gate could not run to a verdict — missing tooling, unanalyzable file, timeout. **Never a pass.** | `2` |
| `SKIPPED` | `·` | `enabled = false` in `.mido.toml`. **Never a pass.** | `2` |

A skipped gate still gets its line and reports its contract as
`enabled = false`, so the waiver is visible. A gate owning no changed file of
its target reports `PASS` with `no rust changes` (there is nothing to break).

## Evidence and fix hints

Each gate returns a one-line summary plus detail lines (printed dim, indented
under its gate line). When a gate blocks, the failure report adds the contract
it enforced — the exact thresholds from `.mido.toml`, with the config file named
— and the canonical fix hints:

| Gate | Fix hints |
|------|-----------|
| `syntax` | *fix the diagnostics in the changed files*; *formatting alone may be auto-fixed: run the formatter in write mode, then re-run* |
| `size` | *split along a real seam — moving the code into another file does not pass this gate* |
| `analysis` | *extract the hard-to-hold unit; padding comments to raise MI does not pass this gate* |
| `tests` | *fix the failing tests; never skip, ignore or loosen an assertion to go green* |
| `coverage` | *add behavior tests for the uncovered lines of the changed files* |
| `mutation` | *every survivor needs a real assertion, or a written equivalence justification* |

## The gates in detail

### 1. `syntax`

Three sub-checks, each an argv command from `[syntax]`: `format`, `lint`,
`typecheck` (defaults above). Diagnostics are attributed back to the changed
files; the summary counts files with diffs and diagnostics in the changed set.
A missing tool makes the gate `INCOMPLETE`. Default timeout: 1800 s.

### 2. `size`

- `tokei` counts non-blank, non-comment lines per file (default fail ≥ 500,
  warn ≥ 300).
- `rust-code-analysis` supplies function units: function LOC (fail ≥ 60,
  warn ≥ 40), cyclomatic complexity (fail ≥ 15, warn ≥ 10), nesting depth
  (fail ≥ 4, warn ≥ 3).
- Function metrics are only computed when `size` or `analysis` is selected.

### 3. `analysis`

- Maintainability index floor `mi_min` (default 20, 0–100, higher better).
- Cognitive complexity ceiling `cognitive_max` (default 15, per function).
- When the analyzer exposes no metric for an input, the gate says so in its
  evidence rather than inventing a number.

### 4. `tests`

Runs `command` (default `["cargo", "test", "--all-features"]`, repeatable via
`--all-features` in the config) with `timeout_secs` (default 900). A failing
test run is `FAIL`; a timeout or missing cargo is `INCOMPLETE`.

### 5. `coverage`

- Parses lcov from `command` (default `cargo llvm-cov … --lcov`).
- Changed files must meet `changed_file_min` (default 80% line coverage).
- Total coverage must not drop by more than `total_drop_max` points versus the
  baseline. Pass `--baseline-lcov PATH` with an lcov from the base revision for
  a true delta; without it, only the changed-file floor is judged.
- Artifacts land under the session's guardrails directory ([[Reports]]).

### 6. `mutation`

- Runs `command` (default `["cargo", "mutants"]`) over `scope`: `"changed"`
  (default), a path, or a glob. With `--path` scope, the named files are
  mutated instead of a diff patch.
- `kill_rate_min` (default 70%) is the share of mutants that must be killed.
- Timeout: `timeout_secs` (default 3600). `tests` and `mutation` can run for
  many minutes — under MCP, the tool call runs as long as the CLI takes
  ([[MCP Server]]).
