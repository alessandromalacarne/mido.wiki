# Targets

`mido` measures **one target at a time**. A target is a cargo crate (or the
workspace) plus the changed-file prefixes it owns.

## Kinds

| Kind | How it is discovered | Scope it owns |
|------|----------------------|---------------|
| **workspace** | the crate (or workspace root) at the repo root | the root's `[workspace] members` |
| **member** | each crate listed in the root `[workspace] members` | `member/` |
| **standalone crate** | a top-level crate directory the workspace excludes | `crate/` |
| **declared** | any `[targets.<name>]` section in `.mido.toml` | `scope`, else `path` + `/` |

`mido --list-targets` prints an aligned `NAME PATH KIND` table (kinds shown are
`workspace`, `member`, `standalone crate`; a declared target is listed as
`member` or `standalone crate` depending on where its path points):

```
targets under /repo:

  NAME      PATH      KIND
  api       api       member
  cli       cli       member
  desktop   desktop   standalone crate
  frontend  frontend  standalone crate
  lib       lib       member
  workspace .         workspace
```

## Picking a target

- **Named** — `mido frontend` resolves by name first, then as a directory
  holding a `Cargo.toml`. An unknown name or a directory without a manifest is a
  setup error (exit 2) naming what it looked for.
- **`auto`** (default) — the narrowest target that covers every changed file a
  target owns. A diff no target owns — docs that live outside every crate, or a
  change to the tooling itself — measures nothing and exits 2, with the changed
  files listed so the reason is visible. A diff spread over several targets is
  not guessed at — the run stops and names which target owns which file; name
  the targets or pass `--all`.
- **`--all`** — every detected target in turn; the first blocked target ends
  the run.

## Measuring paths instead of a diff

`--path` replaces the diff as the source of scope. Use it when there is no diff
worth reading — a fresh checkout, re-verifying a corner of the tree, or a review
of code nobody touched.

```
mido --path src/gates
mido --path lib/src/lib.rs --path cli
```

Each entry is resolved against the repo:

- a **file** is measured as it is;
- a **folder** is walked, hidden entries skipped, in a stable order;
- a **target name** (`workspace`, a member, a standalone crate, a declared
  target) resolves to that target's directory.

The rest of the ladder is unchanged: the `auto` target is still inferred — from
the paths instead of the diff — a named target still wins, `--all` still walks
every target, and each target measures only the paths it owns; a target owning
none of them is skipped with a note. The banner and the report print
`scope  explicit paths` where a diff-based run prints its `base`, and the
mutation gate mutates the named files instead of a diff patch.

`--path` and `--base` are mutually exclusive — there is no base to diff a path
list against — and a path that does not exist, or lives outside the repo, is a
setup error (exit 2).

## Notes

- A deleted source file has nothing to measure; the counting tools choke on a
  path that is not there, so only files that still exist reach them.
- A target that owns none of the selected changes is skipped with a visible
  note, never silently.
