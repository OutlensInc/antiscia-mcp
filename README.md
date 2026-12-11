# Antiscia MCP server

Antiscia (https://antiscia.ai) is a parts data API and remote MCP server for AI design and text-to-CAD agents, with every specification verified against manufacturer catalogs, datasheets, and product pages.
Operated by Outlens, Inc., Antiscia serves manufacturer hardware and electronic component specifications and is unrelated to the astrology term antiscia.

## What it does

AI agents often misread supplier web pages or guess missing dimensions and electrical ratings.
Antiscia reads manufacturer catalogs, datasheets, and product pages, and returns structured JSON where every specification value points back to its source:

- `quote`: the exact sentence or table entry as published by the manufacturer.
- `source_url`: the product page or document the value came from.
- `fetched_at`: the timestamp when Antiscia read the source.
- `read_method`: how the value was read (`api`, web page text, PDF, image, or chart).

Values converted from another unit carry `unit_basis: "converted"`, the original number in `converted_from`, and the conversion formula in `note`.
Dimensions measured by Antiscia from a product's CAD file carry `origin: "antiscia"` and name the CAD file version, filling only fields the manufacturer left blank.
When a field has no value, `gaps` records the reason (such as `not_found_in_read_sources`, `stated_none`, `unclear`, or `source_inconsistent`) instead of leaving the agent to guess.
Responses can also include `buy` (seller price, stock status, and `refreshed_at` timestamp) and `cad` (STEP file links with their license).

## Endpoint and transport

- **MCP endpoint**: `https://antiscia.ai/mcp` (no trailing slash)
- **Transport**: Streamable HTTP (stateless, JSON responses; no local package or background process required)
- **OAuth protected resource metadata**: `https://antiscia.ai/.well-known/oauth-protected-resource/mcp`
- **REST API base URL**: `https://antiscia.ai/api` ([OpenAPI 3.1 description](https://antiscia.ai/openapi.json))

## Authentication and rate limits

Every MCP request requires authentication.
Unauthenticated requests return HTTP `401` with a `WWW-Authenticate` header pointing to the OAuth resource metadata.

1. **OAuth 2.0 sign-in**: MCP clients that support browser authorization (Claude, Claude Code, ChatGPT, Cursor, VS Code, Gemini CLI, Codex) open `antiscia.ai` on first connection so you can sign in and approve access.
2. **Bearer API key**: For servers, CI pipelines, or clients without browser OAuth, send `Authorization: Bearer <API key>`. Create a free self-serve API key at https://antiscia.ai/app/keys (sign in at https://antiscia.ai/app/login).

**Rate limit**: 60 requests per minute per account, shared across all API keys and OAuth app connections on that account.
Requests over the limit receive HTTP `429` with `retry_after` in seconds.

## Tools

The MCP server exposes four read-only tools that return the same responses as the REST API:

| Tool | REST equivalent | Purpose |
| --- | --- | --- |
| `find_parts` | `GET /v1/parts?q=` | Find parts by product name, model, or manufacturer part number (MPN) and return their Antiscia `key`. |
| `get_part` | `GET /v1/parts/{key}` | Get one part's manufacturer specs (with `quote`, `source_url`, `fetched_at`), missing-value `gaps`, and optional `buy`, `cad`, or `source_data` sections. |
| `list_categories` | `GET /v1/categories` and `GET /v1/categories/{category}` | List all part categories with part counts and field names, or inspect one category's units, allowed comparison operators, and fixed-value definitions. |
| `search_parts` | `POST /v1/search` | Filter a category by structured spec conditions (`=`, `>=`, `<=`, `in`, `covers`, `contains`, `contains_any`, `fits_within`), `stock`, and `price_usd`, returning `matched`, `uncertain`, and `excluded` groups. |

## Client setup

### Claude (claude.ai, desktop, and mobile)

Antiscia is listed in the Claude connector directory.
Adding it to your Claude account enables it across claude.ai, desktop, and mobile.

1. Open [Antiscia in the Claude connector directory](https://claude.ai/directory/connectors/antiscia).
2. Click **Connect**, sign in on `antiscia.ai`, and choose **Allow**.

### Claude Code

```bash
claude mcp add --scope user --transport http antiscia https://antiscia.ai/mcp
claude mcp login antiscia
```

On a headless machine or in CI where a browser cannot open, pass an API key instead:

```bash
claude mcp add --transport http antiscia https://antiscia.ai/mcp --header "Authorization: Bearer <YOUR_API_KEY>"
```

### ChatGPT

1. On [chatgpt.com](https://chatgpt.com), open **Settings** > **Apps** > **Advanced settings**, and turn on **Developer mode**.
2. Choose **Create app**, set the name to `Antiscia`, enter `https://antiscia.ai/mcp` as the MCP server URL, and set Authentication to **OAuth**.
3. Sign in on `antiscia.ai` and choose **Allow**, then select **Antiscia** from the **+** menu in a new chat.

### Cursor

One-click install:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=antiscia&config=eyJ1cmwiOiJodHRwczovL2FudGlzY2lhLmFpL21jcCJ9
```

Or add Antiscia to `.cursor/mcp.json` and click **Connect** in Cursor's MCP settings to sign in via OAuth:

```json
{
  "mcpServers": {
    "antiscia": {
      "url": "https://antiscia.ai/mcp"
    }
  }
}
```

### VS Code

One-click install: [Add Antiscia to VS Code](https://vscode.dev/redirect/mcp/install?name=antiscia&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fantiscia.ai%2Fmcp%22%7D)

Or add Antiscia to `.vscode/mcp.json` (VS Code prompts you to sign in when Copilot first calls the server):

```json
{
  "servers": {
    "antiscia": {
      "type": "http",
      "url": "https://antiscia.ai/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini mcp add --scope user --transport http antiscia https://antiscia.ai/mcp
```

Then start Gemini CLI and authenticate:

```text
/mcp auth antiscia
```

### Codex

The Codex CLI, Codex IDE extension, and ChatGPT desktop app share one configuration:

```bash
codex mcp add antiscia --url https://antiscia.ai/mcp
```

If the browser sign-in did not finish, run `codex mcp login antiscia`.
You can also add the server directly in `~/.codex/config.toml` and then run `codex mcp login antiscia`:

```toml
[mcp_servers.antiscia]
url = "https://antiscia.ai/mcp"
```

### Generic Bearer API key configuration

For any Streamable HTTP MCP client that authenticates with static headers instead of OAuth:

```json
{
  "mcpServers": {
    "antiscia": {
      "type": "http",
      "url": "https://antiscia.ai/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_API_KEY>"
      }
    }
  }
}
```

## Example prompts

- `Look up the motor supply voltage range of the Adafruit DC & Stepper Motor Bonnet (4280) and include the exact source quote and URL.`
- `What motor supply voltage and continuous per-channel current does the Adafruit TB6612 breakout (2448) support?`
- `Find in-stock motor driver boards under $25 whose supply voltage covers 5 V to 12 V and continuous current is at least 1 A, with dimensions.`
- `Search for Feather development boards that have a STEMMA QT / Qwiic I2C connector and list any available STEP CAD files.`

## Coverage

Antiscia includes product data from suppliers that have given written permission, plus source-attributed data from publicly available catalogs:

- **Authorized suppliers and live status**: see https://antiscia.ai/sources (for example, Adafruit electronic and hardware products, including published specifications, public US pricing and quantity breaks, stock status, main product photos, and MIT-licensed STEP files from `Adafruit_CAD_Parts`).
- **Current categories, part counts, and filterable fields**: call the `list_categories` MCP tool (`GET https://antiscia.ai/api/v1/categories`) or check https://antiscia.ai for live totals.

**What is not covered**:

- Parts outside the active categories returned by `list_categories` (`GET /v1/categories`) or from suppliers not yet active on https://antiscia.ai/sources.
- Reseller pricing, third-party product photos, or bulk catalog exports.
- Specifications, prices, or CAD files for discontinued items that are listed by name and product link only.
- General engineering advice or unpublished specifications.

## Registry and directory listings

- **Official MCP Registry**: `ai.antiscia/parts` ([registry record](https://registry.modelcontextprotocol.io/v0.1/servers/ai.antiscia%2Fparts/versions/latest))
- **Claude Connector Directory**: https://claude.ai/directory/connectors/antiscia
- **Glama MCP Connector**: https://glama.ai/mcp/connectors/ai.antiscia/parts

## Links and contact

- Website: https://antiscia.ai
- API and MCP documentation (HTML): https://antiscia.ai/docs
- API and MCP documentation (Markdown): https://antiscia.ai/docs.md
- OpenAPI specification: https://antiscia.ai/openapi.json
- Data sources: https://antiscia.ai/sources
- Agent instructions (`llms.txt`): https://antiscia.ai/llms.txt
- Terms of Service: https://antiscia.ai/terms
- Privacy Policy: https://antiscia.ai/privacy
- Contact: hello@antiscia.ai

## License and terms of use

The documentation in this repository is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](./LICENSE).
Configuration snippets and CLI commands in this README and `server.json` may be copied and used without restriction.

Use of the Antiscia API, the Antiscia MCP server, and all part specifications, pricing, stock data, photos, and CAD files returned by the service is governed by the [Antiscia Terms of Service](https://antiscia.ai/terms) and each data source's conditions:

- Attribute the data source when displaying results (for example, `Product data from Adafruit`), link to the supplier's product page, and show the last refresh timestamp with its time zone.
- Keep values inferred by your agent separate from the manufacturer's published specifications.
- Do not copy the catalog in bulk, cache prices or stock for later display, resell the data, republish it as another database or API, or use it to train or fine-tune machine-learning models without written permission.
