# Troubleshooting

Exit code `2` is mido's "cannot give you a verdict" code. It covers setup
errors, nothing-measured runs, and gates that never reached a verdict. Here is
how to tell them apart.

## Nothing was measured

These print an explanation and exit 2 — correctly, because nothing ran:

| Message (start of it) | Cause | Fix |
|-----------------------|-------|-----|
| `nothing changed against <base> — no revision to measure.` | the diff against the inferred base is empty | pass `--base <sha before the change>`, or check out a branch with the work |
| `nothing to measure: the paths given hold no file.` | every `--path` resolved to folders with no files | point at files or populated folders |
| `nothing to measure: no changed file belongs to a cargo target.` | a docs-only or tooling diff no target owns | name a target explicitly if the ladder should run anyway |
| `no gate ran: no changed file belongs to any of the selected target(s).` | `--all`/named targets, none owning the changes | check the targets with `--list-targets` |

## Setup and config errors

All render as `error: <message>` with dim details and a `hint:`, and exit 2.

| Error | Cause | Fix |
|-------|-------|-----|
| ``unknown key `x` in [section]`` | typo in `.mido.toml` — unknown keys are errors on purpose | fix the key; [[Configuration]] lists what each section accepts |
| `` `[syntax] format` must be an array of strings, got string `` | a command written as a shell line | write `["cargo", "test"]` — commands are argv arrays |
| ``unknown target `x` `` | target name/path did not resolve | use `--list-targets`; a path must hold a `Cargo.toml` |
| `` `x` holds no Cargo.toml `` | pointed at a directory that is not a crate | point at a crate directory |
| `` `x` does not exist `` / `` `x` is outside the repo `` | bad `--path` entry | paths are resolved against the repo root |
| `the changed files span more than one target` | auto inference refuses to guess across targets | name the targets, or run `--all` |
| `cargo is not available` | `cargo locate-project` could not run | run inside `nix develop`, or install the Rust toolchain |
| `no language module recognizes this repo` | no root `Cargo.toml` and no `--lang` | force `--lang rust`, or run in a cargo repo |

`--path` together with `--base` is rejected by the CLI itself — there is no base
to diff a path list against.

## `INCOMPLETE` gates

`INCOMPLETE` means the gate could not run to a verdict: a missing tool, an
unanalyzable file, or a timeout. It is never a pass, and the failure report
notes it.

- **Missing tooling** — run inside `nix develop` (cargo, rustfmt, clippy,
  tokei, rust-code-analysis, cargo-llvm-cov, cargo-mutants) and re-run. When
  `cargo` is not on `PATH`, commands go through `nix develop -c …`
  automatically.
- **Timeout** — `tests` defaults to 900 s, `mutation` to 3600 s (syntax to
  1800 s). Raise `timeout_secs` in the gate's section of `.mido.toml` if the
  suite is honestly slower.
- **Unanalyzable input** — the gate says in its evidence which metric it could
  not get. It will not invent a number.

## `SKIPPED` gates

`enabled = false` in `.mido.toml` stops a gate from running. It is reported as
`SKIPPED` with `enabled = false` as its contract, and the run exits 2 — mido
does not let a waiver masquerade as a pass. Remove the key to re-enable the gate.

## The workspace aid

In a worktree nested under `.agents/`, cargo walks up into the main checkout and
cannot resolve the crate's own workspace root (or refuses the package with
"current package believes it's in a workspace when it's not"). The run stops
with `cargo cannot resolve` and the hint to re-run with
`--apply-workspace-aid`. That flag prepends a local `[workspace]` marker to the
target's `Cargo.toml` and marks the file `git update-index --skip-worktree`, so
the aid never commits. Applying it twice is a no-op.

## Why did a whole target get skipped?

A target that owns none of the changed files is skipped with a visible note —
`no changed file belongs to <target> — skipping.` — and does not count as
measured. That is deliberate: measuring nothing there would otherwise read as a
pass.

## Why is the base not what I expected?

The base is picked automatically as `origin/mvp` → `origin/develop` →
`origin/master` → `HEAD`. Pass `--base <ref>` to pin it; the banner and the
report show which base was used.

## Where did the report go?

- `--report PATH` — exactly there (relative paths resolve against the repo).
- Otherwise `$COMMANDCODE_SCRATCHPAD/guardrails-report.md` when the session sets
  that variable; otherwise stdout only.
- Gate artifacts (coverage lcov, mutation output) live under
  `$COMMANDCODE_SCRATCHPAD/guardrails/` or `~/.cache/guardrails/`.

See [[Reports]] for the full anatomy.

## A gate failed

The failure report is the fix list: contract, evidence and hints per gate. The
hints prescribe the honest fix — a real seam for the size gate, a real assertion
for a surviving mutant. See [[Gates]] for what each gate measures.
