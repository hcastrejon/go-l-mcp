# go-l MCP: private, zero-knowledge pages for AI agents

**[go-l (Go Live)](https://go-l.io)** turns dashboards, reports and confidential deliverables into private, encrypted, ephemeral pages that you share without accounts. It also powers **Express Data Rooms** for sharing confidential documents with a small group for a limited time.

This repository holds the public pieces of the go-l MCP server: the registry manifest, the dashboard JSON Schema, the agent skill, client configuration examples and a description of the zero-knowledge client protocol. The server itself is a hosted remote endpoint.

- Website: <https://go-l.io>
- GoLive: <https://go-l.io/golive>
- Express Data Rooms: <https://go-l.io/data-room>
- MCP setup guide: <https://go-l.io/docs/mcp>
- Security model: <https://go-l.io/security>
- mcptry listing: <https://mcptry.com/servers/io.go-l/go-l>

## MCP endpoint

| | |
| --- | --- |
| URL | `https://go-l.io/mcp` |
| Transport | Streamable HTTP |
| Authentication | None. The public preview tools need no API key. |
| Registry name | `io.go-l/go-l` |
| State | Stateless and read-only. Input is processed in memory to validate it and build a link; nothing is stored. |

## Quick install

**Claude Code**

```bash
claude mcp add --transport http go-l https://go-l.io/mcp
```

**VS Code** (Copilot agent mode): add to `.vscode/mcp.json` (see [`examples/vscode-mcp.json`](examples/vscode-mcp.json)):

```json
{
  "servers": {
    "go-l": {
      "type": "http",
      "url": "https://go-l.io/mcp"
    }
  }
}
```

**Cursor**: add to `.cursor/mcp.json` or `~/.cursor/mcp.json` (see [`examples/cursor-mcp.json`](examples/cursor-mcp.json)):

```json
{
  "mcpServers": {
    "go-l": {
      "url": "https://go-l.io/mcp"
    }
  }
}
```

**Claude Desktop, Claude.ai and ChatGPT**: add `https://go-l.io/mcp` as a custom connector with no sign-in. Step-by-step instructions for each client are at <https://go-l.io/docs/mcp>.

Then ask your agent: *"Make me a GoLive dashboard for a board update: MRR $42,000 (+18% MoM), churn 1.9%, runway 18 months, and a 6-month revenue chart."*

## Tools

All four tools are read-only (`readOnlyHint: true`). None of them publishes a page or stores your data.

| Tool | Input | What it does |
| --- | --- | --- |
| `create_golive` | `dashboard` (go-l.dashboard/1) or Markdown `text` | Validates the content in memory and returns an **unencrypted preview link** (`status: "preview"`, `encrypted: false`, `published: false`, `requires_user_action: true`). The user opens the link and clicks **Encrypt & Go Live** in their own browser, which encrypts and publishes the page. Invalid input returns structured errors (`error`, `path`, `expected`, `recoverable`, `suggestion`). |
| `get_catalog` | none | Returns the closed component catalog, field definitions, limits and a valid example. |
| `validate_dashboard` | `dashboard` | Validates a dashboard against the closed catalog and returns structured errors. Nothing is stored. |
| `prepare_dashboard` | `dashboard` | Validates a dashboard and returns the canonical payload, the unencrypted go-l v1 envelope and an editor link with the dashboard in the URL `#fragment`. |

### Dashboard format

Dashboards use the closed `go-l.dashboard/1` schema: [`schema/dashboard-v1.json`](schema/dashboard-v1.json). Components are `kpi_card`, `line_chart`, `bar_chart`, `donut_chart`, `funnel_chart`, `table`, `slides`, `text` and `credentials`. Everything is data: HTML, JavaScript, styles and resource URLs are rejected. A complete example is in [`examples/sample-dashboard.json`](examples/sample-dashboard.json). Agent instructions are in [`golive-skill.md`](golive-skill.md).

## Zero-knowledge architecture

1. **Preview.** `create_golive` returns a preview link (`https://go-l.io/#d=...` or `#t=...`). The content sits in the URL fragment, which browsers never send to a server. A preview is **not encrypted** and **not published**.
2. **Encryption in the browser.** When the user clicks **Encrypt & Go Live**, the browser encrypts the content locally with **AES-256-GCM** (Web Crypto API) using a random 256-bit key generated on the device. The envelope carries a random 96-bit IV and is authenticated, so any change is detected on decryption.
3. **The key never reaches the server.** The decryption key lives only in the URL `#fragment` (`https://go-l.io/s/<id>#k=<key>`). Per RFC 3986, browsers do not send the fragment in HTTP requests, so it never reaches go-l.io, its logs or the `Referer` header. The server stores only opaque ciphertext, the expiry time and a view counter.
4. **Optional PIN.** A link can require a 6-digit PIN. The PIN is never part of the link; the browser derives the decryption key from the key in the link plus the PIN with **PBKDF2-SHA-256 (200,000 iterations)**. Express Data Rooms use the same PBKDF2-SHA-256 parameters for their PIN.
5. **Ephemeral by design.** When views run out, the link expires or the creator burns it, the ciphertext is deleted. Reading pages load no third-party scripts and enforce a strict Content Security Policy.

Security rules for agents:

- Never describe a `#d=` or `#t=` preview link as encrypted or published.
- Never put real passwords, API keys or other secrets in a preview link, and avoid sending them to `/mcp`. `create_golive` rejects the `credentials` component in preview mode.
- Never send, log or ask for the decryption key (the `#k=` part of a published link).

Full details and threat model: <https://go-l.io/security>.

## Repository contents

| Path | Description |
| --- | --- |
| [`server.json`](server.json) | Official MCP Registry manifest for `io.go-l/go-l`. |
| [`schema/dashboard-v1.json`](schema/dashboard-v1.json) | JSON Schema for `go-l.dashboard/1`, as served at <https://go-l.io/schema/dashboard-v1.json>. |
| [`golive-skill.md`](golive-skill.md) | Agent skill for creating GoLives, as served at <https://go-l.io/golive-skill.md>. |
| [`examples/`](examples) | Sample dashboard and MCP client configurations. |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability. |

## Security reports

Email [security@go-l.io](mailto:security@go-l.io). See [`SECURITY.md`](SECURITY.md).

## License

[MIT](LICENSE) © 2026 Tecnología e Ideas para Internet, S.C.
