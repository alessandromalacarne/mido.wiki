# Getting Started

## What you need

`mido` itself is one binary; the gates need tools:

| Gate | Tools |
|------|-------|
| syntax | `cargo fmt`, `cargo clippy`, `cargo check` |
| size | `tokei` |
| analysis | `rust-code-analysis` |
| tests | `cargo test` |
| coverage | `cargo llvm-cov` |
| mutation | `cargo mutants` |

## Install

With Nix (the dev shell brings every gate tool along):

```sh
nix build       # the binary
nix develop     # cargo, rustfmt, clippy, tokei, rust-code-analysis, cargo-llvm-cov, cargo-mutants
```

With cargo:

```sh
cargo build --release
```

When `cargo` is not on `PATH`, every gate command is run through
`nix develop -c …` so the dev shell provides the tools; otherwise commands are
spawned directly.

## First run

`mido` measures one target of the repository. Start by listing what there is:

```sh
mido --list-targets
```

That prints an aligned `NAME PATH KIND` table. Then measure the current change:

```sh
mido
```

With no target named, `mido` uses `auto`: it reads the diff against the inferred
base (`origin/mvp` → `origin/develop` → `origin/master`, else `HEAD`), adds
staged and untracked files, and picks the narrowest target that covers every
changed file. A diff spread over several targets is not guessed at — name the
targets or pass `--all`.

Useful first commands:

```sh
mido frontend                       # one target, by name or path
mido --lang rust                    # force the language module
mido --all                          # every detected target, in turn
mido --gate coverage --gate mutation   # a subset of the ladder
mido --json                         # append the machine-readable verdict
mido --report out.md                # write the markdown report
```

## Reading the output

A run has a shape: the banner opens it, one line per gate walks the ladder, the
verdict panel closes it.

```
╭─ mido ───────────────────────────────────────╮
│ target   workspace (./) [auto]               │
│ base     origin/master                       │
│ revision febf29d1                            │
│ dirty    bddc06f7                            │
│ changed  1 files (1 rust)                    │
╰──────────────────────────────────────────────╯
  src/style.rs

  [1/1] ✓ syntax  clean
      format: 0 file(s) with diffs, 0 of them changed here
      lint: 0 diagnostic(s), 0 of them in changed files
      typecheck: 0 diagnostic(s), 0 of them in changed files

╭─ verdict ──╮
│ SHIP-READY │
╰────────────╯
revision stamp: febf29d11eec8ddb2bdea1f5fb1d01524543dc34 | bddc06f72e892e557a404e502473cd371127778a
```

- The banner names the target and how it was selected (`[auto]` or `[requested]`),
  the base, the revision and dirty-state hashes, and the changed files.
- Each gate line carries its place in the selection, a status glyph, the gate
  name and the one-line summary: `✓` PASS, `✗` FAIL, `!` INCOMPLETE, `·` SKIPPED.
- A blocked run prints the detailed failure report — evidence, contract, fix
  hints — and writes it to the report path ([[Reports]]).

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | `SHIP-READY` — every selected gate ran and passed |
| `1` | `BLOCKED` — at least one gate `FAIL`ed |
| `2` | `BLOCKED` — a gate was `INCOMPLETE` or `SKIPPED`; or the run could not produce a verdict (setup error, nothing measured) |

## Next steps

- **[[CLI]]** — the full flag reference.
- **[[Configuration]]** — adapt thresholds and commands in `.mido.toml`.
- **[[Targets]]** — scope a run to one crate.
- **[[Gates]]** — what each gate checks and how it fails.
- **[[MCP Server]]** — call the ladder from an MCP-speaking agent.
