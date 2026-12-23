# Kimi Code

Run the pinned Knolo MCP server locally over stdio in Kimi Code CLI. Knolo does not require an API key.

## Configuration

Merge the `knolo` entry from [`mcp.json`](mcp.json) into either:

- `~/.kimi-code/mcp.json` (or `$KIMI_CODE_HOME/mcp.json` when set) for all projects.
- `.kimi-code/mcp.json` at the repository root for a single project. A project entry overrides the user entry with the same name.

Replace the example's absolute `--config` path with the absolute path to your server config, including the local pinned Knowledge Image and its policy. See [the server README](../../packages/mcp/README.md) for the config format. Node 20+ and `npx` must already be available to Kimi Code. The sample pins `@knolo/mcp@0.2.6`; `npx` may fetch that package if it is not installed.

Only enable project stdio commands in a trusted workspace. Kimi Code's `/mcp` shows connection status; initial discovery waits at most two seconds by default, while slower servers finish connecting in the background. The local tools use names such as `mcp__knolo__knolo_search` and `mcp__knolo__knolo_status`.

## Offline smoke

From an already built Knolo checkout at the repository root:

```bash
node examples/kimi-code/smoke.mjs
```

The smoke uses the workspace server and [pinned Glama image](../glama/README.md), not `npx` or a live Kimi session. It checks initialization, tool listing, status, search receipt and audit creation, and a nonzero exit for a missing config. A receipt verifies integrity, not truth.

See [the integration guide](../../docs/integrations/kimi-code.md) and [Kimi Code's MCP documentation](https://github.com/MoonshotAI/kimi-code/blob/main/docs/en/customization/mcp.md).
