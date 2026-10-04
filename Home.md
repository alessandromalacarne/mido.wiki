# mido

> "If you want to pass through here, you should at least equip a sword and shield!"
> — [Mido](https://zelda.fandom.com/wiki/Mido), guarding the way into Kokiri Forest

`mido` runs the six-gate verification ladder described by `.mido.toml` against
one target of a repository, and blocks the way until every gate passes. It is
built for LLM agents and the humans reviewing their work: non-interactive by
contract, argv in, verdict out, exit codes `0`/`1`/`2`. The failure report is
written as the next agent's prompt — evidence, contract, and fix hints.

## The ladder

| # | Gate | What it enforces |
|---|------|------------------|
| 1 | `syntax` | formatter, linter and type checker pass on the changed files |
| 2 | `size` | file LOC, function LOC, cyclomatic complexity, nesting depth |
| 3 | `analysis` | maintainability index floor, cognitive complexity ceiling |
| 4 | `tests` | the test command passes |
| 5 | `coverage` | changed-file line coverage, total coverage drop vs a baseline |
| 6 | `mutation` | percentage of mutants killed in the changed code |

A gate that did not run is never a passed gate: missing tooling is `INCOMPLETE`,
a gate disabled in the config is `SKIPPED`, and neither is `SHIP-READY`.

## Start here

- **[[Getting Started]]** — install, first run, reading the output.
- **[[CLI]]** — every flag, exit code and environment variable.
- **[[Configuration]]** — the `.mido.toml` contract, key by key.
- **[[Targets]]** — what a run is scoped to, and how mido picks it.
- **[[Gates]]** — the six gates, their contracts and their defaults.
- **[[Reports]]** — verdicts, exit codes, report files and `--json`.
- **[[MCP Server]]** — serve the ladder to an MCP-speaking agent.
- **[[Troubleshooting]]** — when the ladder says `INCOMPLETE` or refuses to run.
- **[[Development]]** — build, test and self-verify mido.

## Quick look

```sh
nix develop            # the dev shell brings every gate tool
mido --list-targets    # what can be measured here
mido                   # measure the change against the inferred base
```

[mido](https://github.com/alessandromalacarne/mido) is MIT-licensed.
