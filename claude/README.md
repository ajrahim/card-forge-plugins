# Card Forge â€” Official Claude MCP Plugin

Connect **Claude** (Claude.ai, Claude Desktop, Claude Cowork, and Claude Code) directly to your live [Card Forge](https://www.cardxforge.com) tabletop & TCG studio workspace over Streamable HTTP MCP with OAuth 2.1 + PKCE.

- **MCP Endpoint:** `https://www.cardxforge.com/mcp`
- **OAuth 2.1 Discovery:** `https://www.cardxforge.com/.well-known/oauth-protected-resource/mcp`
- **Documentation:** https://www.cardxforge.com/mcp
- **Publisher:** AJR Creative LLC (`support@cardxforge.com`)
- **Privacy Policy:** https://www.cardxforge.com/privacy
- **Terms of Service:** https://www.cardxforge.com/terms

---

## Included Capabilities

### Hosted MCP Tools (`https://www.cardxforge.com/mcp`)
| Tool | Scope | Purpose |
| --- | --- | --- |
| `list_projects` | `projects.read` | List accessible projects with template count, card count, role, and version |
| `get_project` | `projects.read` | Fetch complete project snapshot (templates, fields, rows, version) |
| `get_template` | `projects.read` | Inspect a template's canvas, element layers, conditional `styleRules`, and schema |
| `query_cards` | `projects.read` | Filter cards by keyword, exact field match, or missing artwork slots |
| `validate_card_spec` | `projects.read` | Dry-run validate and normalize a card layout spec without saving |
| `generate_card_asset` | `projects.write` | Generate unlettered TCG foil plates, transparent frames, die-cut badges, or card art |
| `apply_project_changes` | `projects.write` | Atomically commit 1â€“30 edits (`add_fields`, `append_cards`, `update_card`, `delete_cards`, `update_canvas`, `upsert_elements`, `set_style_rules`) guarded by `expectedVersion` and `changeId` |

### Bundled Skills & Slash Commands
- **Skills (`skills/`)**
  - `card-template-designer` â€” Inspect-first layout editing, asset generation, spec validation, and conditional `styleRules`.
  - `deck-balancer-and-qa` â€” Stat/cost curve balancing, batch card authoring, and pre-print artwork QA.
- **Slash Commands (`commands/`)**
  - `/cardxforge:balance-deck` â€” Audit and rebalance deck cost/stat curves.
  - `/cardxforge:audit-artwork` â€” Find cards missing artwork before print export.
  - `/cardxforge:style-factions` â€” Generate data-driven faction/rarity `styleRules`.

---

## Installation

### Claude Code
```bash
claude mcp add --transport http card-forge https://www.cardxforge.com/mcp
```
Or install from the public plugin repository (`https://github.com/ajrahim/card-forge-plugins`, subfolder `claude`):
```bash
claude plugin install ./claude
```

### Claude.ai & Claude Desktop
1. Open **Settings -> Connectors -> Add custom connector** (or install from the Claude Directory once published).
2. Enter `https://www.cardxforge.com/mcp` as the MCP server URL.
3. Click **Connect** to complete OAuth 2.1 + PKCE sign-in with your Card Forge **Pro**, **Team**, or **Studio** account (or authenticate with a Personal Access Token generated in `/account/mcp`).

---

## Data Handling & Privacy

- **Where data is sent:** Tool calls connect over HTTPS exclusively to the hosted Card Forge MCP server at `https://www.cardxforge.com/mcp` (operated by AJR Creative LLC).
- **Authentication:** Users sign in via OAuth 2.1 + PKCE (`S256`) with least-privilege scopes (`projects.read`, `projects.write`) or a user-managed Personal Access Token. Zero API keys or credentials are bundled in this plugin.
- **What data is processed:** Only the Card Forge project IDs, template specs, card rows, style rules, and explicit image-generation prompts requested by the user during a session are read or written to the user's own Card Forge workspace.
- **Revocation & deletion:** Users can revoke OAuth grants or Personal Access Tokens at any time from `https://www.cardxforge.com/account/mcp` and review our full [Privacy Policy](https://www.cardxforge.com/privacy) and [Terms of Service](https://www.cardxforge.com/terms).

---

## Official Claude Directory Submission Checklist

- Manifest located at `.claude-plugin/plugin.json` with valid metadata and zero secrets.
- Remote HTTP server configured in `.mcp.json` (`type: "http"`, `url: "https://www.cardxforge.com/mcp"`).
- OAuth 2.1 Authorization Server Metadata (`/.well-known/oauth-authorization-server`), Protected Resource Metadata (`/.well-known/oauth-protected-resource/mcp`), Dynamic Client Registration (`/oauth/register`), and `S256` PKCE live in production.
- Submit via `https://claude.ai/directory/manage` or PR to `anthropics/claude-plugins-official` pointing to this directory.
