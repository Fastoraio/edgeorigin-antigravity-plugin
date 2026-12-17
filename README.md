# EdgeOrigin Plugin for Google Antigravity

Connect Google Antigravity directly to your authorized **EdgeOrigin** website using OAuth 2.0 (PKCE S256) and EdgeOrigin's scoped remote MCP connector (`https://edgeorigin.app/mcp/agents`).

Each connection authorizes one website with least-privilege scopes — no passwords, session cookies, or static API tokens need to be shared in chat.

## What's Included

- **Remote MCP Server (`edgeorigin`)**: Streamable HTTP connector at `https://edgeorigin.app/mcp/agents` with OAuth 2.0 discovery and Dynamic Client Registration.
- **Skill (`manage-edgeorigin`)**: Guides safe site audits, private draft creation, read-back verification, and confirmation before live edits or publishing.

## Access Scopes

When you click **Sign in** in Antigravity, your browser opens `edgeorigin.app` so you can pick your website and the minimum access level needed:

| Access Level | Capabilities |
| --- | --- |
| **Read** (default) | Inspect site context, posts, pages, media, and available job listings |
| **Draft** | Create private blog post drafts |
| **Publish** | Publish drafts when site policy allows |
| **Full site control** | Site administration tools (themes, plugins, settings, live edits, deletion) for authorized site admins |

## Managing or Revoking Access

View or revoke active connections at any time from [EdgeOrigin Connections](https://edgeorigin.app/oauth/agents/connections).

## Installation

Install directly in Google Antigravity CLI:

```bash
agy plugin install https://github.com/Fastoraio/edgeorigin-antigravity-plugin
```

Or validate and install from a local clone:

```bash
agy plugin validate --strict .
agy plugin install .
```
