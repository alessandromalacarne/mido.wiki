# Development

## Build and test

```sh
nix develop
cargo fmt
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

## Self-verification

`mido` is verified with its own ladder: this repo carries a `.mido.toml` and
the six gates are run against the diff before handoff. The failure report is the
artifact the next attempt reads, and a verdict is bound to the revision it
measured (`HEAD` plus a dirty-state hash) — a green run from before the last
edit cannot be replayed on it.

The report lands at `$COMMANDCODE_SCRATCHPAD/guardrails-report.md` when the
session sets a scratchpad; `--report PATH` overrides it ([[Reports]]).

## Layout

| Module | Role |
|--------|------|
| `src/cli.rs` | the argv surface and exit codes |
| `src/mcp.rs` | the MCP server: `mido mcp` speaks JSON-RPC on stdio, with the tool schemas and argv mapping in `src/mcp/` |
| `src/lang/` | language modules: the rust module's embedded defaults, parsers, targets and workspace aid |
| `src/session.rs` | one run: what is measured, in what order, what is printed |
| `src/targets.rs` | target scoping, path lists and diff ownership |
| `src/config/` | `.mido.toml` loading, validation and defaults |
| `src/gates/` | the six gates and their reporting |
| `src/report.rs` | verdicts, gate lines, panels, failure report, markdown report |
| `src/style.rs` | the styling vocabulary: colour, glyphs, terminal detection |
| `src/process.rs` | process execution, git queries, `nix develop` fallback |

## Maintaining this wiki

The wiki is a separate git repository:

```sh
git clone git@github.com:alessandromalacarne/mido.wiki.git
cd mido.wiki
# edit the .md pages (flat — no folders), then:
git add -A && git commit -m "docs: …" && git push
```

- `Home.md` is the landing page, `_Sidebar.md` is the navigation shown on every
  page, `_Footer.md` the footer.
- Cross-page links use wiki syntax — `[[Getting Started]]` (hyphens in file
  names read as spaces, so `MCP-Server.md` is linked as `[[MCP Server]]`).

Keep the pages mirroring the code: when a flag, key or exit code changes in
`src/`, the corresponding page in [[CLI]], [[Configuration]], [[Gates]] or
[[Reports]] changes with it.
