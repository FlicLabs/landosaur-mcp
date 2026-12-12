---
name: landosaur
description: >-
  Zero-auth Streamable HTTP MCP server for Landosaur (landosaur-mcp v1.15.0, 11 live tools): search official public-agency land offerings and direct listings by state, price, acreage, or polygon; run federal GIS Parcel X-Ray checks; query USDA/FHFA land price benchmarks via the Land Atlas; and prepare or revise shared private land listing drafts.
license: MIT
compatibility: Streamable HTTP MCP client (https://landosaur.com/api/mcp/)
metadata:
  author: FlicLabs / Landosaur
  version: "1.0.0"
  homepage: https://landosaur.com
  repository: https://github.com/FlicLabs/landosaur-mcp
---

# Landosaur MCP Server (`landosaur-mcp` v1.15.0)

Use this skill whenever the user needs capabilities provided by **Landosaur** via its live Streamable HTTP Model Context Protocol (MCP) server.

## 1. Connect the Remote MCP Server

- **Streamable HTTP Endpoint:** `https://landosaur.com/api/mcp/`
- **Website / Docs:** https://landosaur.com
- **Official MCP Registry ID:** `io.github.FlicLabs/landosaur`

Authentication: **Zero-auth** (no API key or account required).

```bash
claude mcp add --transport http landosaur https://landosaur.com/api/mcp/
```

## 2. Live MCP Tools (11 Verified Tools)

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `prepare_land_listing` | `title`, `location`, `apn`, `region`, `zoning`, `road_access`, +16 more | Make a shareable review link for land in any country or territory. Use confirmed facts and local units. Check publish_supported or GET /api/listings/?markets=1. Use asking_price… |
| `start_shared_land_listing` | `draft`*, `confirmed`* | Create a private listing draft for a landowner, broker and their AI assistants. Return the seller review link and broker link. Use only confirmed land facts. |
| `open_shared_land_listing` | `draft_url`* | Read the latest parcel details, review checklist and revision from the shared draft link. Use the revision when saving. |
| `save_shared_land_listing` | `draft_url`*, `revision`*, `draft`*, `confirmed`*, `client_review_requested` | Save the complete revised draft to the same link after the user reviews the changes. Carry forward unchanged details. If asked to send the latest saved facts to the landowner for… |
| `start_shared_land_listing_batch` | `drafts`*, `confirmed`* | Create one private review link for multiple confirmed properties. Each property needs an address, a parcel ID, a pin, or a public reference. Give batch_url to the landowner and… |
| `inspect_land_listing_agent` | `client_url`* | Check the agent or brokerage name and default country from the user’s Landosaur client link. Show the recipient before asking the user to share their private draft. |
| `send_land_listing_to_agent` | `client_url`*, `draft_url`*, `confirmed`* | Put the existing editable private draft in the confirmed agent’s Landosaur inbox. Ask the user to approve sharing that draft with the recipient returned by… |
| `send_land_listing_batch_to_agent` | `client_url`*, `batch_url`*, `confirmed`* | Send the existing editable batch of properties to the confirmed agent’s Landosaur inbox. Check the recipient with inspect_land_listing_agent and get approval to share the full… |
| `search_land` | `q`, `country`, `state`, `mode`, `currency`, `min_price`, +8 more | Search by country, price, acreage, jurisdiction, keyword, or drawn polygon. Default country US uses USD. Other markets include AU (AUD), BE (EUR), CA (CAD), GB (GBP), CZ (CZK)… |
| `parcel_xray` | `lat`, `lon`, `q`, `precision`, `layer`, `county_fips` | Check federal parcel data by coordinates or U.S. place. For electric utility rates alone, set layer to utility and supply the five-digit county_fips. |
| `get_land_atlas` | `state`, `include_counties` | Get land benchmarks and active public-agency supply at query time, optionally filtered by two-letter state. Published price summaries are dated snapshots. |

## 3. Recommended Workflows

1. Search official public-agency land listings under $25,000 with at least 5 acres via Landosaur.
2. Run a federal Parcel X-Ray check on coordinates for flood zones, wetlands, soils, and utility rates.
3. Pull Land Atlas benchmarks and active public-agency land supply for Texas or Arizona.

## 4. Guardrails

- Call the live MCP tools directly rather than guessing or fabricating responses.
- Verify required parameters against the live tool schema before invoking state-changing tools.
- For full endpoint details and privacy/security terms, consult https://landosaur.com/llms.txt and https://github.com/FlicLabs/landosaur-mcp/blob/main/SECURITY.md.
