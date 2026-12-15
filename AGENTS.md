# AGENTS.md

This repository documents ARCNM's hosted MCP servers. ARCNM runs them; there
is no server code here and nothing to install, build or test.

## Files

- `README.md`: how to connect each client, the tools, toolsets, prompts and
  scopes, and what each call costs.
- `server.json`: the MCP Registry manifest of `io.arcnm/arcnm`.
- `server-pay.json`: the MCP Registry manifest of `io.arcnm/arcnm-pay`.

## The two servers

| Server | Endpoint | Sign-in |
|---|---|---|
| ARCNM | `https://api.arcnm.io/mcp-server/mcp` | OAuth with an ARCNM account, or an API key as a bearer token |
| ARCNM pay | `https://api.arcnm.io/mcp-server/pay/mcp` | None: the agent pays per call in USDC (x402) |

Each serves a card with its name and version:
`https://api.arcnm.io/mcp-server/mcp/server-card` and
`https://api.arcnm.io/mcp-server/pay/mcp/server-card`.

## Checks

There is no build and no test suite. Before you change a file:

- Every tool, prompt, toolset and scope you name must be one the server
  serves today: check it against https://arcnm.io/docs/mcp.
- The `version` in `server.json` and `server-pay.json` must equal the version
  on the matching server card. Both files must stay valid JSON:
  `python -c "import json; [json.load(open(f)) for f in ('server.json', 'server-pay.json')]"`.

## What a call costs

- With an account, a calculation is billed only when it succeeds: one part in
  one costing environment is one calculation. Failed runs, `4xx`/`5xx`
  responses and `Idempotency-Key` replays cost nothing. Reading a result costs
  nothing.
- Without an account, on the pay server: EUR 0.89 per calculation, VAT
  included; a price check is free and returns a binding offer. A supplier
  search costs EUR 0.09 for up to 2 shops and EUR 0.02 for each further shop
  it delivers; a match for a part EUR 0.19, or EUR 0.49 with a drawing that
  has a text layer, for up to 3 shops and EUR 0.02 for each further shop asked
  for; 25 at most.

## Where ARCNM is described

- API description (OpenAPI 3.1): https://api.arcnm.io/api/v1/openapi-public.json
- Documentation: https://arcnm.io/docs/mcp and https://arcnm.io/docs/pay-per-call
- Index for agents: https://arcnm.io/llms.txt
- Runnable examples: https://github.com/arcnm/arcnm-examples
