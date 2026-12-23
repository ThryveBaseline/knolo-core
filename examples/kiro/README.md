# Kiro MCP example

Example Model Context Protocol (stdio) server configuration for [Kiro](https://kiro.dev), wiring the workspace `@knolo/mcp` server into Kiro.

## Files

- `mcp.json` — Kiro MCP server registry entry. Start the Knolo MCP server with `npx -y @knolo/mcp@0.2.6 --config <absolute-path>` (documented use only; do not execute `npx` here; `npx` may download the package when you run it yourself).
- `smoke.mjs` — offline smoke test: starts the workspace `packages/mcp/bin/knolo-mcp.mjs` stdio server against the local pinned `examples/glama` image and checks `initialize`, `tools/list`, `knolo_status`, `knolo_search` (qr_ receipt + audit file), and that a missing config fails closed.

## Placement

Per the Kiro MCP configuration docs, Kiro reads:

- `~/.kiro/settings/mcp.json` (user level)
- `.kiro/settings/mcp.json` at the repository root (workspace level; overrides the user-level file of the same name)

Copy `mcp.json` into the location you want to use, replace `/absolute/path/to/knolo-mcp.json` with the absolute path to your Knolo MCP config, and reload Kiro.

## Server behavior

- stdio `command` + `args`; local by default; `disabled: false`.
- `url`, `env`, `environment_id`, and `autoApprove` are not set by this example — do not autoapprove anything or weaken trust/security.
- Project commands run only in trusted workspaces — do not bypass trust.
- No API key is required for Knolo.

## Smoke test

Run from the repository root:

```
node examples/kiro/smoke.mjs
```

The test uses the workspace local binary (no `npx`, no network). See `docs/integrations/kiro.md` for the full integration notes.

## Read-only tools

- `knolo_search` — query permitted content in a pinned image; successful searches produce a receipt.
- `knolo_get` — retrieve permitted content.
- `knolo_verify` — verify mounted image or receipt evidence.
- `knolo_status` — inspect mounted image status.

These are the base tools for the pinned demo. See the [MCP package documentation](../../packages/mcp/README.md) for configuration and policy details.
