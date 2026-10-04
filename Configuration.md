# Configuration

`.mido.toml` is the tool contract. Rust ships a built-in baseline — the same
document minus the repo-specific `script` key, embedded as
`src/lang/rust/defaults.toml` — so a cargo project with no config still gets the
commands and thresholds below. The file overrides the baseline key by key.

`version = 1` is required; without it the run warns (on stderr) and continues.

Unknown keys, wrong types and malformed commands are **config errors on purpose**
(exit 2): a typo cannot silently disable a gate or move a threshold.

## Top level

| Key | Type | Meaning |
|-----|------|---------|
| `version` | integer | schema version; must be `1` |
| `script` | string | optional: repo-relative path of the runner this ladder belongs to. Must point at an existing file. Shown in the banner and the report |
| `failure` | table | see below |
| `syntax`, `size`, `analysis`, `tests`, `coverage`, `mutation` | tables | the gate sections |
| `targets` | table | optional per-target overrides: `[targets.<name>]` |

## Gate sections

### `[syntax]`

| Key | Type | Default |
|-----|------|---------|
| `enabled` | bool | `true` |
| `format` | argv | `["cargo", "fmt", "--check"]` |
| `lint` | argv | `["cargo", "clippy", "--all-targets", "--all-features", "--", "-D", "warnings"]` |
| `typecheck` | argv | `["cargo", "check"]` |

### `[size]`

| Key | Type | Default |
|-----|------|---------|
| `enabled` | bool | `true` |
| `tool` | string | `"tokei"` |
| `file_loc` | `{warn, fail}` | `{ warn = 300, fail = 500 }` |
| `function_loc` | `{warn, fail}` | `{ warn = 40, fail = 60 }` |
| `complexity` | `{warn, fail}` | `{ warn = 10, fail = 15 }` |
| `nesting` | `{warn, fail}` | `{ warn = 3, fail = 4 }` |

### `[analysis]`

| Key | Type | Default |
|-----|------|---------|
| `enabled` | bool | `true` |
| `tool` | string | `"rust-code-analysis"` |
| `mi_min` | number | `20` (maintainability index floor, 0–100) |
| `cognitive_max` | number | `15` (cognitive complexity, per function) |

### `[tests]`

| Key | Type | Default |
|-----|------|---------|
| `enabled` | bool | `true` |
| `command` | argv | `["cargo", "test", "--all-features"]` |
| `timeout_secs` | integer | `900` |

### `[coverage]`

| Key | Type | Default |
|-----|------|---------|
| `enabled` | bool | `true` |
| `command` | argv | `["cargo", "llvm-cov", "--all-features", "--lcov", "--output-path", "lcov.info"]` |
| `changed_file_min` | number | `80` (percent line coverage for changed files with new logic) |
| `total_drop_max` | number | `0` (percentage points of total coverage you tolerate losing) |

### `[mutation]`

| Key | Type | Default |
|-----|------|---------|
| `enabled` | bool | `true` |
| `command` | argv | `["cargo", "mutants"]` |
| `scope` | string | `"changed"` — `"changed"`, a path, or a glob |
| `timeout_secs` | integer | `3600` |
| `kill_rate_min` | number | `70` (percent of mutants killed) |

### `[failure]`

| Key | Type | Default |
|-----|------|---------|
| `max_attempts_per_gate` | integer | `3` — distinct hypotheses the report allows per gate |

## Per-target overrides

`[targets.<name>]` declares a target and can override any root gate section for
it:

```toml
[targets.frontend]
path     = "frontend"            # directory holding the crate (default: the target name)
scope    = ["frontend/"]         # changed-file prefixes this target owns (default: path + "/")
manifest = "frontend/Cargo.toml" # default: path + "/Cargo.toml"

[targets.frontend.tests]
command = ["cargo", "test", "--features", "wasm"]
```

Root commands are inherited by workspace members only — a standalone crate (one
the root manifest excludes) does not inherit them, so `--all-features` written
for the workspace root does not break a wasm crate.

## Rules

- Every command is an **argv array**, never a shell line: `["cargo", "test"]`,
  not `"cargo test | tail"`. A string command is a config error with the
  migration example in the hint.
- Unknown keys are errors naming the key and its section; misspelled sections
  too. Thresholds accept exactly `warn` and `fail`.
- `enabled = false` stops a gate from running — it is still reported as
  `SKIPPED` with `enabled = false` as its contract, and a skipped gate is never
  a pass (exit 2).
- A `script` that is not a string, or that points at a missing file, is a config
  error.

## Example

This repo's own config, mirroring the embedded baseline:

```toml
version = 1
script  = "src/main.rs"        # optional: the runner this ladder belongs to

[syntax]
format    = ["cargo", "fmt", "--check"]
lint      = ["cargo", "clippy", "--all-targets", "--all-features", "--", "-D", "warnings"]
typecheck = ["cargo", "check"]

[size]
tool         = "tokei"
file_loc     = { warn = 300, fail = 500 }
function_loc = { warn = 40,  fail = 60  }
complexity   = { warn = 10,  fail = 15  }
nesting      = { warn = 3,   fail = 4   }

[analysis]
tool          = "rust-code-analysis"
mi_min        = 20
cognitive_max = 15

[tests]
command      = ["cargo", "test", "--all-features"]
timeout_secs = 900

[coverage]
command          = ["cargo", "llvm-cov", "--all-features", "--lcov", "--output-path", "lcov.info"]
changed_file_min = 80
total_drop_max   = 0

[mutation]
command       = ["cargo", "mutants"]
scope         = "changed"
timeout_secs  = 3600
kill_rate_min = 70

[failure]
max_attempts_per_gate = 3
```
