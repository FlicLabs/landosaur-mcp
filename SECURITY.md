# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in Landosaur (`https://landosaur.com/api/mcp/`) or this repository's plugin/skill manifests, please report it responsibly instead of opening a public issue:

- **Email:** [hello@landosaur.com](mailto:hello@landosaur.com) (subject line: `[SECURITY] landosaur-mcp`)
- **GitHub Security Advisories:** Use the private vulnerability reporting flow in this repository's Security tab (`https://github.com/FlicLabs/landosaur-mcp/security/advisories`).

Please include reproduction steps, affected endpoint or file path, and potential impact. We acknowledge reports within 48 hours and coordinate disclosure once a fix is verified.

## Security Architecture

- **Declarative remote MCP manifests:** This repository publishes declarative manifests (`server.json`, `.mcp.json`, `mcp.json`, plugin manifests, and Markdown Agent Skills) pointing to `https://landosaur.com/api/mcp/`.
- **Zero-auth public MCP endpoint:** Read and tool calls on this endpoint do not require an API key or account credentials.
- Anyone with a shared draft link can read and edit it. Keep it private and get the landowner’s approval before sharing or saving.
- The report pricing tool takes no arguments. Enter parcel and contact details on Landosaur. A random reference can connect a report link to a paid order.
- Usage counts include method, tool, a broad client category, timing and error status. They exclude tool arguments, results, draft links and raw client identifiers.
