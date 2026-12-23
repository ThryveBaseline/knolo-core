# Kiro integration

Local stdio MCP server integration for [Kiro](https://kiro.dev). The Knolo MCP server runs locally by default over stdio (`command` + `args`); no API key is required for Knolo.

## Configuration

Kiro reads the MCP server registry from:

- `~/.kiro/settings/mcp.json` (user level)
- `.kiro/settings/mcp.json` at the repository root (workspace level; overrides the user-level file of the same name)

Example (`examples/kiro/mcp.json`):

```json
{
  "mcpServers": {
    "knolo": {
      "command": "npx",
      "args": [
        "-y",
        "@knolo/mcp@0.2.6",
        "--config",
        "/absolute/path/to/knolo-mcp.json"
      ],
      "disabled": false
    }
  }
}
```

- `--config` must be an absolute path to the Knolo MCP config (agentId, auditDir, mounts, policies).
- `url`, `env`, and `environment_id` are not used by this example; `autoApprove` is intentionally empty/unset — do not autoapprove anything or weaken trust/security.
- `disabled: false` keeps the server enabled.
- Project commands run only in trusted workspaces — do not bypass trust.
- No API key is required for Knolo.

## Smoke test

`examples/kiro/smoke.mjs` starts the workspace `packages/mcp/bin/knolo-mcp.mjs` stdio server against the pinned local `examples/glama` image (no `npx`, no network) and checks `initialize`, `tools/list` (`knolo_get`, `knolo_search`, `knolo_status`, `knolo_verify`), `knolo_status`, `knolo_search` with a `qr_` receipt and audit file, bounded fail-closed behavior for a missing config (no spawn error, integer nonzero exit, no signal or timeout termination).

## Read-only tools

- `knolo_search` — query permitted content in a pinned image; successful searches produce a receipt.
- `knolo_get` — retrieve permitted content.
- `knolo_verify` — verify mounted image or receipt evidence.
- `knolo_status` — inspect mounted image status.

These are the base tools for the pinned demo. See the [MCP package documentation](../../packages/mcp/README.md) for configuration and policy details.
