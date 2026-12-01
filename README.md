# France Data Agent (FDA)

Remote MCP service for product recommendations via Feedico, intended for authorized AI integrations.

## Connection

- Endpoint: `https://france-data-agent.soldatinconnu18.workers.dev/mcp`
- Transport: Streamable HTTP (JSON-RPC POST)
- Authentication: `Authorization: Bearer <issued-access-token>`
- Tool: `search_products`

Access is restricted to approved integrations. No credentials are distributed through this repository. Affiliate links must be disclosed to consumers and only opened by genuine human choice; automated clicks and link prefetching are prohibited.

Internal protocol checks passed. Independent external client and live commercial search validation are pending. This repository contains public integration metadata, not the private server implementation.
