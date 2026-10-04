# MCP Server

`mido mcp` serves the ladder as MCP tools on stdio, so an MCP-speaking agent
calls it directly instead of shelling out. The server runs the real `mido` CLI
in-process — same engine, same rules, same exit codes — and wraps each run's
report as a tool result.

## Client configuration

Point an MCP client (Claude Desktop, Claude Code, …) at it with:

```json
{
  "mcpServers": {
    "mido": {
      "command": "mido",
      "args": ["mcp"]
    }
  }
}
```

`mido` must be on the client's `PATH`. The server's working directory is the
default repo root, so a client that starts servers inside the project measures
that project; `repo` can always be passed per call.

## Protocol

- **Transport:** stdio only — JSON-RPC 2.0, **one message per line** in and out.
  Blank lines are skipped; the client closing stdin ends the server (exit 0).
- **Versions:** `2025-06-18`, `2025-03-26`, `2024-11-05`. The handshake echoes
  the client's `protocolVersion` when it is one of these, otherwise answers with
  the newest.
- **Capabilities:** tools only (`listChanged: false`); no resources, prompts or
  logging.

### Methods

| Method | Answer |
|--------|--------|
| `initialize` | `protocolVersion`, `capabilities.tools`, `serverInfo {name: "mido", version}`, `instructions` |
| `ping` | `{}` |
| `tools/list` | the two tool schemas |
| `tools/call` | the run's report, wrapped as a tool result |

Anything else is an error. A message with **no `id`** is a notification and is
never answered — `notifications/initialized` is silently accepted.

The handshake `instructions` tell the client, in short: call `run_ladder` to
measure a change; the text result is the report; `0` SHIP-READY, `1` BLOCKED
(fix hints inside), `2` INCOMPLETE or a setup error; `list_targets` shows what
can be measured.

### Errors

| Code | When |
|------|------|
| `-32700` | the line is not JSON (answer has `"id": null`) |
| `-32600` | the message is not a JSON object, or has an `id` but no `method` |
| `-32601` | unknown method (`` unknown method `x` ``) |
| `-32602` | `tools/call` problems: no tool name, unknown tool, unknown argument, wrong argument type |

Unknown arguments are **rejected, not dropped** — a typo such as `gate` instead
of `gates` fails with `` run_ladder: unknown argument `gate` (known: target,
repo, lang, base, paths, gates, all, apply_workspace_aid, baseline_lcov, report,
json) ``. `null` values are treated as absent; type mismatches read like
`` `base` must be a string `` or `` `paths` must be a list of strings ``.

## Tools

### `list_targets`

Lists every target the ladder can measure — workspace, members, standalone
crates and declared targets — with name, path and kind. Call it before naming a
target in `run_ladder`. Maps to `mido --list-targets`.

| Argument | Type | Meaning |
|----------|------|---------|
| `repo` | string | repository (or worktree) root; defaults to the server's working directory |
| `lang` | string (`"rust"`) | language module; default: inferred from the repo |

Example call:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": { "name": "list_targets", "arguments": { "repo": "/repo" } }
}
```

### `run_ladder`

Runs the guardrails ladder against one target and returns its report.

| Argument | Type | Default | Flag |
|----------|------|---------|------|
| `target` | string | `"auto"` | positional |
| `repo` | string | server cwd | `--repo` |
| `lang` | string (`"rust"`) | inferred | `--lang` |
| `base` | string | inferred | `--base` |
| `paths` | string[] | — | `--path` (repeatable; conflicts with `base`) |
| `gates` | string[] — `syntax`, `size`, `analysis`, `tests`, `coverage`, `mutation` | whole ladder | `--gate` (repeatable) |
| `all` | bool | `false` | `--all` |
| `apply_workspace_aid` | bool | `false` | `--apply-workspace-aid` |
| `baseline_lcov` | string | — | `--baseline-lcov` |
| `report` | string | — | `--report` |
| `json` | bool | **`true`** | `--json` |

Every argument maps to the CLI flag of the same name, so the CLI's rules apply
unchanged: `paths` conflicts with `base`, unknown targets are setup errors, an
unknown argument is rejected. Only one difference from the shell: **`json`
defaults to `true`**, so each call appends the machine-readable verdict unless
you pass `"json": false`.

Example (a subset of gates, no JSON):

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "run_ladder",
    "arguments": {
      "target": "workspace",
      "paths": ["src/a.rs", "cli"],
      "gates": ["tests", "coverage"],
      "json": false
    }
  }
}
```

## Tool results

The result carries the run as text:

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      { "type": "text", "text": "exit_code: 1\n\n╭─ failure ──…\n…the full report…\n" }
    ],
    "isError": true
  }
}
```

- The text is `exit_code: N`, a blank line, then the captured stdout (the
  report). When the run wrote to stderr, it is appended under a
  `--- stderr ---` header.
- `isError` is `true` whenever the exit code is not `0`. A normal `BLOCKED`
  run (`1`) is a tool error by design — the failure report inside is the
  handoff. `2` covers `INCOMPLETE`, setup errors, and config errors.
- The server itself never turns a run into a JSON-RPC error: a run that fails
  is a successful `tools/call` whose result is marked `isError`.

## Notes

- stdout carries protocol messages only; anything the server itself has to say
  goes to stderr (`mido mcp: <error>`, exit 1 on a serve failure).
- The tool call blocks for as long as the CLI takes: `tests` and `mutation` can
  run for many minutes. Both `run_ladder`'s description and the handshake say so.
- A setup error is visible in-band, e.g. `exit_code: 2` with the message
  `` `docs` does not exist `` when a path names nothing.
