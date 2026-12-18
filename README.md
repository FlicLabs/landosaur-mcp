# Landosaur — U.S. Public-Agency Land Map, Parcel X-Ray & Atlas MCP

[![FlicLabs/landosaur-mcp MCP server](https://glama.ai/mcp/servers/FlicLabs/landosaur-mcp/badges/score.svg)](https://glama.ai/mcp/servers/FlicLabs/landosaur-mcp) [![skills.sh](https://img.shields.io/badge/skills.sh-landosaur--mcp-111827)](https://skills.sh/fliclabs/landosaur-mcp) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.FlicLabs%2Flandosaur-2563eb)](https://registry.modelcontextprotocol.io/v0/servers?search=landosaur) [![Validate Manifests & Skills](https://github.com/FlicLabs/landosaur-mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/FlicLabs/landosaur-mcp/actions/workflows/validate.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Search land, check parcels, compare benchmarks and draft listings for free. You must get the landowner’s approval before creating a share link, saving edits or sending a draft to an agent. Anyone with the link can read and edit the draft.

Call `get_land_report_pricing` with no arguments for a link to Landosaur’s optional $20 parcel report. Enter parcel and contact details on Landosaur, review the total and pay once through Stripe. No closing fee or subscription. The remote MCP server can’t order reports, charge cards or publish listings.

- **Remote MCP Endpoint:** `https://landosaur.com/api/mcp/`
- **Live Server Info:** `landosaur-mcp` `v1.16.0` (12 verified live tools)
- **Official MCP Registry:** `io.github.FlicLabs/landosaur`
- **Website & Documentation:** [https://landosaur.com](https://landosaur.com)
- **Privacy & Security:** [https://github.com/FlicLabs/landosaur-mcp/blob/main/SECURITY.md](https://github.com/FlicLabs/landosaur-mcp/blob/main/SECURITY.md) · [SECURITY.md](./SECURITY.md)

---

## Install as a Plugin or Agent Skill

### Claude Code Plugin Marketplace (MCP Server + Skill)
```text
/plugin install landosaur --marketplace FlicLabs/landosaur-mcp
```
Or add the marketplace first:
```text
/plugin marketplace add FlicLabs/landosaur-mcp
/plugin install landosaur@landosaur
```

### Universal Agent Skills CLI (`npx skills`)
Works across Claude Code, Codex, Cursor, Windsurf, OpenClaw, OpenCode, Antigravity, and other Agent Skills clients:
```bash
npx skills add FlicLabs/landosaur-mcp
```

### Validated Multi-Client Manifests Included
- **Official MCP Registry & Glama:** `server.json` (`io.github.FlicLabs/landosaur`) + `glama.json`
- **Claude Code:** `.claude-plugin/marketplace.json` + `.claude-plugin/plugin.json` + `.mcp.json`
- **OpenAI Codex:** `.codex-plugin/plugin.json` + `.mcp.json`
- **Cursor:** `.cursor-plugin/marketplace.json` + `.cursor-plugin/plugin.json` + `mcp.json`
- **Open Agent Plugins 1.0.0:** `plugin.json` + `mcp.json` + `skills/landosaur/SKILL.md`

---

## Connect the Remote MCP Server (All Clients)

> **Zero-Auth:** No API key or account signup is required to connect and call tools.

### Claude Code
```bash
claude mcp add --transport http landosaur https://landosaur.com/api/mcp/
```

### Claude Desktop
1. Open **Settings → Connectors → Add custom connector** and enter `https://landosaur.com/api/mcp/`.
2. Or add via `mcp-remote` in `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "landosaur": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://landosaur.com/api/mcp/"]
    }
  }
}
```

### OpenAI Codex
```bash
codex mcp add landosaur --url https://landosaur.com/api/mcp/
```
Or add to `~/.codex/config.toml`:
```toml
[mcp_servers.landosaur]
url = "https://landosaur.com/api/mcp/"
```

### Cursor
[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20Landosaur%20MCP-111827)](https://cursor.com/en/install-mcp?name=landosaur&config=eyJ1cmwiOiAiaHR0cHM6Ly9sYW5kb3NhdXIuY29tL2FwaS9tY3AvIn0%3D)

Or add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "landosaur": {
      "url": "https://landosaur.com/api/mcp/"
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "landosaur": {
      "serverUrl": "https://landosaur.com/api/mcp/"
    }
  }
}
```

### Cline
Add to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "landosaur": {
      "type": "streamableHttp",
      "url": "https://landosaur.com/api/mcp/",
      "disabled": false
    }
  }
}
```

### Roo Code
Add to `.roo/mcp.json` or `mcp_settings.json`:
```json
{
  "mcpServers": {
    "landosaur": {
      "type": "streamable-http",
      "url": "https://landosaur.com/api/mcp/"
    }
  }
}
```

### OpenCode
Add to `opencode.json`:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "landosaur": {
      "type": "remote",
      "url": "https://landosaur.com/api/mcp/",
      "enabled": true
    }
  }
}
```

### OpenClaw
Add to `~/.openclaw/openclaw.json`:
```json
{
  "mcp": {
    "servers": {
      "landosaur": {
        "url": "https://landosaur.com/api/mcp/",
        "transport": "streamable-http"
      }
    }
  }
}
```

### VS Code (GitHub Copilot)
[![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20Landosaur%20MCP-007ACC)](https://vscode.dev/redirect/mcp/install?name=landosaur&config=%7B%22name%22%3A%20%22landosaur%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A//landosaur.com/api/mcp/%22%7D)

Or add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "landosaur": {
      "type": "http",
      "url": "https://landosaur.com/api/mcp/"
    }
  }
}
```

### Zed
Add to Zed `settings.json`:
```json
{
  "context_servers": {
    "landosaur": {
      "url": "https://landosaur.com/api/mcp/"
    }
  }
}
```

### Antigravity
Add to `~/.gemini/config/mcp_config.json`:
```json
{
  "mcpServers": {
    "landosaur": {
      "url": "https://landosaur.com/api/mcp/"
    }
  }
}
```


---

## Verified Live MCP Tools (12 Tools)

Documented directly from live `POST https://landosaur.com/api/mcp/` JSON-RPC `tools/list` (`landosaur-mcp` v1.16.0):

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `prepare_land_listing` | `title`, `location`, `apn`, `region`, `zoning`, `road_access`, +16 more | Make a shareable review link for land in any country or territory. Use confirmed facts and local units. Check publish_supported or GET /api/listings/?markets=1. Use asking_price for… |
| `start_shared_land_listing` | `draft`*, `confirmed`* | Create a private listing draft for a landowner, broker and their AI assistants. Return the seller review link and broker link. Use only confirmed land facts. |
| `open_shared_land_listing` | `draft_url`* | Read the latest parcel details, review checklist and revision from the shared draft link. Use the revision when saving. |
| `save_shared_land_listing` | `draft_url`*, `revision`*, `draft`*, `confirmed`*, `client_review_requested` | Save the complete revised draft to the same link after the user reviews the changes. Carry forward unchanged details. If asked to send the latest saved facts to the landowner for review… |
| `start_shared_land_listing_batch` | `drafts`*, `confirmed`* | Create one private review link for multiple confirmed properties. Each property needs an address, a parcel ID, a pin, or a public reference. Give batch_url to the landowner and broker_url… |
| `inspect_land_listing_agent` | `client_url`* | Check the agent or brokerage name and default country from the user’s Landosaur client link. Show the recipient before asking the user to share their private draft. |
| `send_land_listing_to_agent` | `client_url`*, `draft_url`*, `confirmed`* | Put the existing editable private draft in the confirmed agent’s Landosaur inbox. Ask the user to approve sharing that draft with the recipient returned by inspect_land_listing_agent. Both… |
| `send_land_listing_batch_to_agent` | `client_url`*, `batch_url`*, `confirmed`* | Send the existing editable batch of properties to the confirmed agent’s Landosaur inbox. Check the recipient with inspect_land_listing_agent and get approval to share the full batch. Each… |
| `search_land` | `q`, `country`, `state`, `mode`, `currency`, `min_price`, +8 more | Search by country, price, acreage, jurisdiction, keyword, or drawn polygon. Default country US uses USD. Other markets include AU (AUD), BE (EUR), CA (CAD), GB (GBP), CZ (CZK), DE (EUR)… |
| `parcel_xray` | `lat`, `lon`, `q`, `precision`, `layer`, `county_fips` | Check federal parcel data by coordinates or U.S. place. For electric utility rates alone, set layer to utility and supply the five-digit county_fips. |
| `get_land_atlas` | `state`, `include_counties` | Get land benchmarks and active public-agency supply at query time, optionally filtered by two-letter state. Published price summaries are dated snapshots. |
| `get_land_report_pricing` | None | Get a link for the optional $20 parcel report. The buyer reviews the total and pays on the website. |

---

## Machine Discovery Endpoints

| Standard | Live URL |
| --- | --- |
| Streamable HTTP MCP Endpoint | [`https://landosaur.com/api/mcp/`](https://landosaur.com/api/mcp/) |
| OpenAPI Spec | [`https://landosaur.com/openapi.json`](https://landosaur.com/openapi.json) |
| LLM Documentation | [`https://landosaur.com/llms.txt`](https://landosaur.com/llms.txt) |

---

## Security, Privacy & License

- **Security:** See [SECURITY.md](./SECURITY.md) for responsible disclosure and architecture details.
- **Privacy:** [https://github.com/FlicLabs/landosaur-mcp/blob/main/SECURITY.md](https://github.com/FlicLabs/landosaur-mcp/blob/main/SECURITY.md)
- **Changelog:** See [CHANGELOG.md](./CHANGELOG.md)
- **License:** [MIT](./LICENSE)
