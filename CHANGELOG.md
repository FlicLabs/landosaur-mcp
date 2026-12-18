# Changelog

All notable changes to `FlicLabs/landosaur-mcp` are documented in this file.

## [1.16.0] - 2026-12-18

- Added `get_land_report_pricing` for the one-time $20 parcel report. Checkout stays on Landosaur and Stripe.
- Limited the size and frequency of remote requests, including parcel lookups and changes to shared drafts.
- Explained who can use shared links and when to get the landowner’s approval.

## [1.0.0] - 2026-12-12

### Added
- Official MCP Registry `server.json` (`2025-12-11` schema) with `io.github.FlicLabs/landosaur`, `<=100`-char description, PNG/SVG icons, and Streamable HTTP remote `https://landosaur.com/api/mcp/`.
- Multi-client plugin manifests for Claude Code (`.claude-plugin/`), Cursor (`.cursor-plugin/`), OpenAI Codex (`.codex-plugin/`), and Open Agent Plugins 1.0.0 (`plugin.json`, `mcp.json`, `.mcp.json`).
- `glama.json` ownership manifest, `skills/landosaur/SKILL.md` documenting all 11 live verified tools, `assets/icon.png` + `assets/icon.svg`, and `SECURITY.md`.
- GitHub Actions CI (`validate.yml`) and Official MCP Registry OIDC publishing workflow (`publish-mcp-registry.yml`).
