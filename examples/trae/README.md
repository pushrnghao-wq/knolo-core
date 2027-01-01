# Trae

MCP server config for [Trae](https://www.trae.ai). The server runs locally over
stdio and does not need an API key. Knolo does not call a model; Trae owns the
model.

## Configuration

Global: open **Settings → MCP → Add → Create Manually** and paste the
`mcpServers.knolo` entry from [`mcp.json`](mcp.json), or use **Raw Config
(JSON)** to merge it into Trae's `mcp.json`.

Project only: turn on **Enable Project MCP** in **Settings → MCP**, then put
the same entry in `.trae/mcp.json` at the project root. Only enable project MCP
for repositories you trust: a project config can name a local command.

```json
{
  "mcpServers": {
    "knolo": {
      "command": "npx",
      "args": ["-y", "@knolo/mcp@0.2.7", "--config", "/absolute/knolo-mcp.json"],
      "env": {
        "START_MCP_TIMEOUT_MS": "30000",
        "RUN_MCP_TIMEOUT_MS": "120000"
      }
    }
  }
}
```

Replace `/absolute/knolo-mcp.json` with the absolute path to your Knolo MCP
config pointing at a pinned local Knowledge Image. A missing or relative path
fails closed. `npx` and Node 20+ must be on the `PATH` Trae uses. The two
timeout variables are Trae's documented stdio-server fields (milliseconds);
they give the first `npx` download and a search call room to finish. The
server does not listen on a port and has no remote URL.

After adding the server, enable it for the agent that should use it
(**Settings → MCP**, then the agent's MCP/tool selection). Trae caps MCP at
40 tools across all servers, so disable servers the agent does not need.

## Smoke test

From the repository root, after building `@knolo/core` and `@knolo/mcp`:

```bash
npm run build --workspace @knolo/core
npm run build --workspace @knolo/mcp
node examples/trae/smoke.mjs
```

`smoke.mjs` validates `mcp.json` (pinned package, absolute `--config`,
numeric Trae timeouts), mounts the pinned demo image in
[`examples/glama`](../glama/README.md) with a temporary `knolo-mcp.json`, runs
`initialize`, `tools/list`, `knolo_status`, `knolo_verify`, and
`knolo_search` over stdio, confirms a `qr_` receipt file is written to
`auditDir`, and confirms that a missing config fails closed. It does not call
`npx` and does not contact the network.

## Tools

Without a `kar` block the server exposes `knolo_search`, `knolo_get`,
`knolo_verify`, and `knolo_status`. Adding a `kar` block also exposes
`knolo_kar_evaluate`, `knolo_kar_verify`, and `knolo_cortex_verify`.

A receipt is an integrity check. It does not mean a claim is proven.

## Related

- [Trae integration](../../docs/integrations/trae.md)
- [`@knolo/mcp` README](../../packages/mcp/README.md) for server config details

---

## License

Apache-2.0
