# Trae

Trae can launch the published Knolo MCP server over stdio. The example is
[`examples/trae/mcp.json`](../../examples/trae/mcp.json). Knolo does not call a
model and does not read an API key. The host owns the model.

Add the `mcpServers.knolo` entry globally via **Settings → MCP → Add →
Create Manually** (or **Raw Config (JSON)**), or scope it to one project:
turn on **Enable Project MCP** in **Settings → MCP** and put the entry in
`.trae/mcp.json` at the project root. Only enable project MCP for trusted
repositories, because a project config can name a local command.

Replace `/absolute/knolo-mcp.json` with the absolute path of a Knolo MCP
config that points at a pinned local Knowledge Image. A missing or relative
path fails closed. `npx` and Node 20+ must be on the `PATH` Trae uses.
`@knolo/mcp@0.2.7` is the npm release. The `START_MCP_TIMEOUT_MS` and
`RUN_MCP_TIMEOUT_MS` entries in `env` are Trae's documented stdio timeout
fields. The server does not listen on a port. There is no remote URL.

Enable the server for the agent that should use it. Trae passes at most 40
MCP tools across all servers, so turn off servers an agent does not need.

A mount without a `kar` block exposes `knolo_search`, `knolo_get`,
`knolo_verify`, and `knolo_status`. A mount with a `kar` block also exposes
`knolo_kar_evaluate`, `knolo_kar_verify`, and `knolo_cortex_verify`. Pins,
policy, and the audit directory stay in the config file. Tool arguments cannot
set the caller, the image, or the policy.

`knolo_search` writes an `openclaw-knolo-query-v1` receipt before it returns
hits. Each hit carries an object id and the image state root.

A receipt is an integrity check. It does not mean a claim is proven.
Verification checks the image bytes, the state root, and the policy root.

The server does not download images, write knowledge, or call a model. An
unwritable audit directory returns `AUDIT_UNAVAILABLE` and no hits.

To run the offline smoke test from a `knolo-core` checkout:

```bash
npm run build --workspace @knolo/core
npm run build --workspace @knolo/mcp
node examples/trae/smoke.mjs
```

Server configuration is documented in the
[`@knolo/mcp` README](../../packages/mcp/README.md). Trae MCP configuration
is documented at https://docs.trae.ai/ide/add-mcp-servers.
