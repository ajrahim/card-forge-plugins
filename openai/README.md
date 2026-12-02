# Card Forge — Official OpenAI Codex & ChatGPT MCP Plugin

Connect **OpenAI Codex** (Codex CLI & Codex App) and **ChatGPT** directly to your live [Card Forge](https://www.cardxforge.com) tabletop & TCG studio workspace over Streamable HTTP MCP with OAuth 2.1 + PKCE.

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
| `apply_project_changes` | `projects.write` | Atomically commit 1–30 edits (`add_fields`, `append_cards`, `update_card`, `delete_cards`, `update_canvas`, `upsert_elements`, `set_style_rules`) guarded by `expectedVersion` and `changeId` |

### Bundled Agent Skills (`skills/`)
- `card-template-designer` — Inspect-first template design, asset generation, spec validation, and conditional `styleRules`.
- `deck-balancer-and-qa` — Stat/cost curve balancing, batch card authoring, and pre-print artwork QA.

---

## Installation

### OpenAI Codex CLI
Add the hosted Streamable HTTP server directly:
```bash
codex mcp add card-forge --url https://www.cardxforge.com/mcp
codex mcp login card-forge
```
Or install this plugin bundle from the OpenAI Plugins Directory (`openai/plugins`) once listed.

### ChatGPT Apps & MCP Connectors
1. Open **ChatGPT -> Settings -> Apps & Connectors -> Create / Add MCP Connector** (or install from the official OpenAI Directory once published).
2. Set the MCP server URL to `https://www.cardxforge.com/mcp` with **OAuth** authentication.
3. Authorize with your Card Forge **Pro**, **Team**, or **Studio** account.

---

## Data Handling & Privacy

- **Where data is sent:** Tool calls connect over HTTPS exclusively to the hosted Card Forge MCP server at `https://www.cardxforge.com/mcp` (operated by AJR Creative LLC).
- **Authentication:** Users sign in via OAuth 2.1 + PKCE (`S256`) with least-privilege scopes (`projects.read`, `projects.write`) or a user-managed Personal Access Token. Zero API keys or credentials are bundled in this plugin.
- **What data is processed:** Only the Card Forge project IDs, template specs, card rows, style rules, and explicit image-generation prompts requested by the user during a session are read or written to the user's own Card Forge workspace.
- **Revocation & deletion:** Users can revoke OAuth grants or Personal Access Tokens at any time from `https://www.cardxforge.com/account/mcp` and review our full [Privacy Policy](https://www.cardxforge.com/privacy) and [Terms of Service](https://www.cardxforge.com/terms).

---

## Official OpenAI Plugin Directory Submission Checklist

- Manifest located at `.codex-plugin/plugin.json` with complete `interface` metadata (`developerName`, `privacyPolicyURL`, `termsOfServiceURL`, `websiteURL`, `composerIcon`, `logo`, `brandColor`, and 3 `defaultPrompt` items <= 128 chars each).
- Remote Streamable HTTP server declared in `.mcp.json` (`type: "http"`, `url: "https://www.cardxforge.com/mcp"`) with zero hardcoded credentials.
- OAuth 2.1 + PKCE (`S256`) + Dynamic Client Registration (`/oauth/register`) + RFC 9728 Protected Resource Metadata live in production.
- Submit via `openai/plugins` or the OpenAI Platform directory portal using `https://github.com/ajrahim/card-forge-plugins` (subfolder `openai`) as the plugin root.
