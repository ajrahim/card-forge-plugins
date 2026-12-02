# Card Forge — Official Google Gemini CLI MCP Extension

Connect **Google Gemini CLI** directly to your live [Card Forge](https://www.cardxforge.com) tabletop & TCG studio workspace over Streamable HTTP MCP with OAuth 2.1 + PKCE.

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

### Bundled Context, Commands & Skills
- **Context Playbook (`GEMINI.md`)** — Loaded automatically on session start to enforce inspect-first reads, spec dry-runs, and atomic `expectedVersion` + `changeId` writes.
- **Custom Slash Commands (`commands/card-forge/*.toml`)**
  - `/card-forge:balance-deck` — Audit and rebalance deck cost/stat curves.
  - `/card-forge:audit-artwork` — Find cards missing artwork before print export.
  - `/card-forge:style-factions` — Generate data-driven faction/rarity `styleRules`.
- **Agent Skills (`skills/`)**
  - `card-template-designer`
  - `deck-balancer-and-qa`

---

## Installation & Authentication

### Local Link (Development / Testing)
```bash
cd gemini
gemini extensions link .
```

### Install from Repository
```bash
git clone https://github.com/ajrahim/card-forge-plugins.git
gemini extensions link ./card-forge-plugins/gemini
```

### Sign In via OAuth 2.1
Inside Gemini CLI, verify the extension is active and sign in to your Card Forge **Pro**, **Team**, or **Studio** account:
```text
/extensions list
/mcp auth card-forge
```
Gemini CLI automatically discovers Card Forge's OAuth 2.1 + PKCE + Dynamic Client Registration metadata via `https://www.cardxforge.com/.well-known/oauth-protected-resource/mcp` and stores tokens securely in your OS keychain.

---

## Data Handling & Privacy

- **Where data is sent:** Tool calls connect over HTTPS exclusively to the hosted Card Forge MCP server at `https://www.cardxforge.com/mcp` (operated by AJR Creative LLC).
- **Authentication:** Users sign in via OAuth 2.1 + PKCE (`S256`) with least-privilege scopes (`projects.read`, `projects.write`) or a user-managed Personal Access Token. Zero API keys or credentials are bundled in this extension.
- **What data is processed:** Only the Card Forge project IDs, template specs, card rows, style rules, and explicit image-generation prompts requested by the user during a session are read or written to the user's own Card Forge workspace.
- **Revocation & deletion:** Users can revoke OAuth grants or Personal Access Tokens at any time from `https://www.cardxforge.com/account/mcp` and review our full [Privacy Policy](https://www.cardxforge.com/privacy) and [Terms of Service](https://www.cardxforge.com/terms).

---

## Official Gemini Extensions Gallery Submission Checklist

- Valid `gemini-extension.json` at the extension root with `httpUrl: "https://www.cardxforge.com/mcp"`, `oauth.enabled: true`, `scopes: ["projects.read", "projects.write"]`, and `contextFileName: "GEMINI.md"`.
- Zero hardcoded API keys or static tokens anywhere in the bundle.
- Custom TOML commands under `commands/card-forge/` and Agent Skills under `skills/`.
- Submit to the official Gemini CLI Extensions Gallery (`https://geminicli.com/extensions`).
