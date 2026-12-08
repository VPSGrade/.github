# VPSGrade

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24985983.svg)](https://doi.org/10.5281/zenodo.24985983) [![VPSGrade MCP connector](https://glama.ai/mcp/connectors/com.vpsgrade/vps-prices/badges/score.svg)](https://glama.ai/mcp/connectors/com.vpsgrade/vps-prices) [![mcptry](https://mcptry.com/badge/com.vpsgrade/vps-prices)](https://mcptry.com/servers/com.vpsgrade/vps-prices) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.vpsgrade%2Fvps--prices-0A1A3A)](https://registry.modelcontextprotocol.io/v0/servers?search=com.vpsgrade) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-vpsgrade%2Fvps--prices-F5B700)](https://huggingface.co/datasets/vpsgrade/vps-prices) [![License: CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)

**The independent price index for VPS and cloud servers.** Free open data, a public API and an **MCP server** for AI assistants.

We track what VPS plans really cost: the first-term price, the term it needs, the renewal price and the 3-year cost, each with a source link and a checked date. History goes back to 2023 from provider pages, provider APIs and web archives. Published prices, not benchmarks; hands-on testing comes later.

## MCP server: VPS prices inside your AI assistant

Free, read-only, no API key. Listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=vpsgrade) as `com.vpsgrade/vps-prices`.

```text
https://vpsgrade.com/mcp
```

**Claude Code**

```bash
claude mcp add --transport http vpsgrade https://vpsgrade.com/mcp
```

**Cursor, VS Code, Windsurf** (`mcp.json`)

```json
{ "mcpServers": { "vpsgrade": { "url": "https://vpsgrade.com/mcp" } } }
```

**Claude Desktop / claude.ai / ChatGPT:** add a custom connector with the URL above. Steps for every client: https://vpsgrade.com/ai/

| Tool | What it does |
|---|---|
| `search_plans` | Find plans by budget, RAM, vCPU, region and use case |
| `get_plan` | One plan: first price, term, renewal, specs and sources |
| `compare_plans` | Up to 6 plans, true cost over 1 to 3 years, USD, EUR or INR |
| `cheapest_for` | Lowest total cost for given RAM, vCPU and years |
| `price_history` | Dated price points with source links, 2023 to now |
| `recent_price_changes` | Real price changes in the last N days |
| `explain_renewal` | What you pay first and the month the price jumps |

Try: *"What will Hostinger KVM 1 cost me over 3 years, and when does the price jump?"*

## Data and links

| | |
|---|---|
| Website | https://vpsgrade.com |
| Price index | https://vpsgrade.com/index/ |
| Renewal Jump Index | https://vpsgrade.com/index/renewal-jump/ |
| REST API (OpenAPI 3.1) | https://vpsgrade.com/openapi.json |
| Open data, updated daily (CC BY 4.0) | [vps-prices](https://github.com/VPSGrade/vps-prices) |
| Embed live prices | https://vpsgrade.com/embed/ |

Report a wrong price: https://vpsgrade.com/contact/ or hello@vpsgrade.com
