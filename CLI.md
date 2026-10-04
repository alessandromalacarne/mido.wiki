# CLI

```
mido [TARGET] [--lang LANG] [--repo PATH] [--base REF] [--path PATH]… [--gate GATE]…
     [--all] [--list-targets] [--apply-workspace-aid] [--baseline-lcov PATH]
     [--report PATH] [--json]
mido mcp
```

## Arguments and flags

| Argument | Type | Default | Meaning |
|----------|------|---------|---------|
| `TARGET` | positional | `auto` | target name or path; `auto` is inferred from the diff |
| `--lang LANG` | `rust` | inferred | language module; a root `Cargo.toml` selects `rust` |
| `--repo PATH` | path | cwd | repository (or worktree) root |
| `--base REF` | string | inferred | ref the changed files are computed against |
| `--path PATH` | path, repeatable | — | measure these files, folders or target names instead of the diff; conflicts with `--base` |
| `--gate GATE` | repeatable | all six | run only the named gates: `syntax`, `size`, `analysis`, `tests`, `coverage`, `mutation` |
| `--all` | switch | off | run every detected target, in turn |
| `--list-targets` | switch | off | print the detected targets and exit |
| `--apply-workspace-aid` | switch | off | add the local `[workspace]` aid to a worktree's manifest |
| `--baseline-lcov PATH` | path | — | lcov from the base revision, for the coverage delta |
| `--report PATH` | path | see [[Reports]] | write the markdown report to this file |
| `--json` | switch | off | append the machine-readable verdict to the output |
| `mcp` (subcommand) | — | — | serve the ladder as MCP tools on stdio ([[MCP Server]]) |

### Target

Default `auto`. A named target is resolved first by name (see [[Targets]]),
then as a directory holding a `Cargo.toml`; a typo is a setup error listing the
known target names, not a silent fallback.

### Base

When `--base` is omitted, the first of `origin/mvp`, `origin/develop`,
`origin/master`, else `HEAD` is used. Changed files are the merge-base diff plus
staged and untracked files.

### `--path`

Replaces the diff as the source of scope: use it when there is no diff worth
reading (fresh checkout, re-verifying a corner of the tree). Each entry is
resolved against the repo — a file is measured as it is, a folder is walked
(hidden entries skipped, stable order), a target name resolves to its directory.
`--path` and `--base` are mutually exclusive. A path that does not exist, or
lives outside the repo, is a setup error (exit 2).

### `--gate`

The six gates run in ladder order by default; with `--gate` the selected subset
runs **in the order given** — `--gate tests --gate syntax` runs `tests` first.
Each gate still reports its line with the position in the selection (`[1/2]`).

### `--all`

Runs every detected target in turn, each with its own banner and verdict. The
first blocked target ends the run.

### `--apply-workspace-aid`

In a worktree nested under `.agents/`, cargo walks up into the main checkout and
cannot resolve the crate's own workspace root. `mido` probes with
`cargo locate-project --workspace`; when the answer is wrong, the run stops with
a setup error pointing at this flag. It prepends a `[workspace]` marker to the
target's `Cargo.toml` and marks the file `git update-index --skip-worktree`, so
the aid is local-only and never committed.

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | `SHIP-READY` — every selected gate ran and passed |
| `1` | `BLOCKED` with at least one `FAIL` |
| `2` | `BLOCKED` with an `INCOMPLETE` or `SKIPPED` gate; a setup error; or a run that measured nothing |

## Environment

| Variable | Effect |
|----------|--------|
| `COMMANDCODE_SCRATCHPAD` | where the default report and gate artifacts are written (see [[Reports]]) |
| `NO_COLOR` | non-empty switches colour off |
| `TERM=dumb` | switches colour off |
| `HOME` | fallback cache root (`~/.cache/guardrails/`) when no scratchpad is set |

Colour is only painted when stdout is a terminal; a piped run stays byte-for-byte
plain and never writes the live `running…` line.

## Examples

```sh
mido                                   # inferred target and base
mido frontend                          # a named target
mido --lang rust --repo ~/work/api     # explicit module and repo
mido --base origin/main                # measure against another base
mido --path src/gates                  # measure a folder, no diff read
mido --path lib/src/lib.rs --path cli  # repeat for a file and a target name
mido --gate coverage --gate mutation   # a subset, in the order given
mido --json                            # append the machine-readable verdict
mido --report out.md                   # explicit report path
mido --baseline-lcov base.info         # coverage delta against a base revision
mido --list-targets                    # what can be measured here
mido mcp                               # serve MCP on stdio
```
