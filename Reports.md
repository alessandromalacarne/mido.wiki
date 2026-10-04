# Reports

## Verdicts

| Verdict | Exit | Meaning |
|---------|------|---------|
| `SHIP-READY` | `0` | every selected gate ran and passed |
| `BLOCKED — gate=FAIL, …` | `1` | at least one gate failed |
| `BLOCKED — gate=INCOMPLETE, …` | `2` | a gate could not run to a verdict (missing tool, unanalyzable file, timeout) |
| `BLOCKED — gate=SKIPPED, …` | `2` | a gate was disabled in the config, or nothing was measured |

A `SKIPPED` gate is not a passed gate: `0` is reserved for gates that actually
ran and passed. `INCOMPLETE` is never a pass either — fix the tooling (usually
`nix develop`) and re-run before handing the work off.

`0`/`1`/`2` also serve for runs that measured nothing: a diff no target owns, an
empty `--path` selection, or a setup error exits `2` — "no gate ran" is written
out explicitly.

## Output anatomy

The banner opens a target's run:

```
╭─ mido ───────────────────────────────────────╮
│ target   workspace (./) [auto]               │
│ base     origin/master                       │
│ revision febf29d1                            │
│ dirty    bddc06f7                            │
│ changed  1 files (1 rust)                    │
╰──────────────────────────────────────────────╯
  src/style.rs
```

- `target` — name, directory, and how it was selected (`[auto]` or
  `[requested]`).
- `base` — or `scope  explicit paths` for a `--path` run.
- `revision` / `dirty` — short (8-char) hashes; the full ones are in the
  revision stamp and the report.
- `changed` — files owned by this target, with the count of source files.
- `runner` — appears when `.mido.toml` declares `script`.
- Up to 20 changed files are listed under the panel (`… and N more` beyond).

Then one line per gate walks the ladder — `  [2/6] ✗ size  summary` — with
detail lines dim, indented. While a slow gate runs, a terminal sees a
`[place] ⋯ name  running…` line rewritten in place when the answer lands; a
piped run never writes it.

Colour: green `PASS`, red `FAIL`, yellow `INCOMPLETE`, dim `SKIPPED`. A piped
run paints nothing (the glyph is the fallback channel), and `NO_COLOR`
(non-empty) or `TERM=dumb` switch colour off by hand.

## Revision stamp

Every measured target closes with the verdict panel and the full revision stamp:

```
╭─ verdict ──╮
│ SHIP-READY │
╰────────────╯
revision stamp: febf29d11eec8ddb2bdea1f5fb1d01524543dc34 | bddc06f72e892e557a404e502473cd371127778a
```

The stamp is `HEAD` plus a dirty-state hash (`git status --short | git
hash-object --stdin`), so a verdict is bound to the exact revision it measured —
a green verdict cannot be reused on changed code.

## The failure report

A blocked run prints the failure report first — the artifact meant to be handed
to the next attempt:

```
╭─ failure ───────────────╮
│ BLOCKED — size=FAIL     │
│ target   workspace (./) │
│ revision febf29d1       │
│ dirty    b1ab9f36       │
│ base     origin/master  │
│ failing  1 of 1 gates   │
╰─────────────────────────╯

  [2/6] ✗ size — FAIL
      summary   worst function 74 sloc / cc 1 (oversized_demo)
      contract  `.mido.toml` [size] file_loc.fail=500, function_loc.fail=60, complexity.fail=15, nesting.fail=4
      evidence
        - file src/size_demo.rs: 74 code lines (ok)
        - src/size_demo.rs: oversized_demo has function_loc 74 (fail >= 60)
      fix
        - split along a real seam — moving the code into another file does not pass this gate
```

Each blocked gate carries its position in the ladder, the contract it enforced
(the thresholds, with the config file named), the evidence, and the fix hints; a
gate that passed is not restated. An `INCOMPLETE` report adds the note that
missing tooling (`nix develop`) is never a pass.

## Report files

- `--report PATH` — explicit location; a relative path is resolved against the
  repo root. `--report` (relative or absolute) always wins.
- Without `--report`, the report goes to
  `$COMMANDCODE_SCRATCHPAD/guardrails-report.md` when the session sets that
  variable; otherwise only stdout carries it.
- The markdown report (passing or blocked) opens with the verdict, revision,
  dirty hash, base, target, runner and changed-file count, then a
  `Gate | Status | Evidence` table and a section per gate with its contract,
  evidence and fix hints. After writing, the run prints
  `report written to <path>`.

Gate artifacts (coverage lcov, mutation output) live under
`$COMMANDCODE_SCRATCHPAD/guardrails/` or `~/.cache/guardrails/` when no
scratchpad is set.

## `--json`

`--json` appends the machine-readable verdict after the human output:

```json
{
  "target": "workspace",
  "verdict": "SHIP-READY",
  "revision": "febf29d11eec8ddb2bdea1f5fb1d01524543dc34",
  "dirty": "bddc06f72e892e557a404e502473cd371127778a",
  "gates": [
    { "gate": "syntax", "status": "PASS", "summary": "clean" }
  ]
}
```

With `--all`, each measured target prints its own banner, verdict and JSON
object; the first blocked target ends the run.

## Errors and warnings

- Errors lead with a red `error:` and step their details and `hint:` back to
  dim; exit 2.
- Warnings lead with a yellow `warning:` on stderr (for example, a config
  without `version = 1`).
- `--list-targets` prints an aligned `NAME PATH KIND` table and exits 0.
