# Kimi Code integration

The [Kimi Code CLI](https://github.com/MoonshotAI/kimi-code) can run Knolo's read-only MCP server over local stdio. The example pins `@knolo/mcp@0.2.6` and needs no Knolo API key.

Use the [sample configuration](../../examples/kimi-code/mcp.json) from the [example directory](../../examples/kimi-code/README.md). Add its `knolo` entry to `~/.kimi-code/mcp.json` (or `$KIMI_CODE_HOME/mcp.json`) or to the repository-root `.kimi-code/mcp.json`. Project entries override the same name at user level. Replace the absolute placeholder following `--config` with a real absolute path to a Knolo server config describing the pinned image, agent, audit directory and policy. Node 20+ and `npx` are prerequisites for the published sample.

Kimi Code only enables project stdio entries in trusted workspaces. Review the command and arguments before trusting a repository; do not disable workspace trust to run this example. Initial discovery waits up to two seconds by default, and slower connections continue in the background. Use `/mcp` to inspect the connection. Tools follow the `mcp__<server>__<tool>` naming convention, e.g. `mcp__knolo__knolo_get`.

## Offline verification

From a built Knolo checkout:

```bash
node examples/kimi-code/smoke.mjs
```

This local smoke validates the sample shape and drives the workspace server against the pinned Glama fixture. It checks initialization, the four basic tools, status and search, a `qr_` receipt and audit file, and fail-closed behavior for a missing config. It does not start Kimi or fetch npm packages. A receipt is an integrity check, not proof that a claim is true.

See [server configuration](../../packages/mcp/README.md) and [Kimi Code MCP documentation](https://github.com/MoonshotAI/kimi-code/blob/main/docs/en/customization/mcp.md).
