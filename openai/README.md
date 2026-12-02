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

### Hosted MCP Tools (14 Tools on `https://www.cardxforge.com/mcp`)
| Tool | Scope | Purpose |
| --- | --- | --- |
| `list_projects` | `projects.read` | List accessible projects with template names, card count, role, and version |
| `get_project` | `projects.read` | Fetch complete project snapshot (accepts `projectId` or `projectName`) |
| `get_template` | `projects.read` | Inspect a template's canvas, layers, conditional `styleRules`, and schema |
| `query_cards` | `projects.read` | List, search, filter, sort, and paginate cards from any project or deck |
| `search_cards_across_projects` | `projects.read` | Search for cards by keyword, field value, or missing art across all projects |
| `analyze_deck_stats` | `projects.read` | Compute cost/stat curves, faction distributions, duplicates, z-score outliers, and binding QA |
| `validate_card_spec` | `projects.read` | Dry-run validate and normalize a card layout spec without saving |
| `simulate_playtest` | `projects.read` | Deal opening hands (`draw_hand`), start live Player vs AI games (`start_match`), or run 1–100 AI-vs-AI simulations (`auto_sim`) |
| `export_deck` | `projects.read` | Export CSV, JSON, Markdown spoiler tables, or 9-up / 69-up pre-print manifests |
| `create_project` | `projects.write` | Create a brand-new Card Forge project with custom schema, themed template, and starter cards |
| `add_cards` | `projects.write` | Add or generate 1–50 cards in one step (auto-creating missing columns + optional AI artwork) |
| `design_template` | `projects.write` | Design a new or updated template in `basic` or `advanced` (AI foil plate) mode, or from a reference image URL/data URL |
| `generate_card_asset` | `projects.write` | Generate unlettered TCG foil plates, transparent frames, die-cut badges, or card art |
| `apply_project_changes` | `projects.write` | Atomically commit 1–30 edits (cards, fields, template CRUD, canvas, elements, `styleRules`) guarded by `expectedVersion` and `changeId` |

### Bundled Agent Skills (`skills/`)
- `card-template-designer` — Basic, advanced, and reference-image template design, asset generation, and conditional `styleRules`.
- `deck-balancer-and-qa` — Quantitative curve auditing (`analyze_deck_stats`), rebalancing, and print-manifest QA.
- `card-set-generator` — Brainstorming, balancing, and adding/generating new cards and projects with optional AI art.
- `playtest-arena` — Live Player-vs-AI matches with hidden AI hand rules, opening-hand tests, and Monte Carlo balance simulations.
- `cross-project-librarian` — Cross-project card search, sorting/filtering, deck transfers, and CSV/JSON/Markdown exports.

---

## Installation

### OpenAI Codex CLI
```bash
codex mcp add card-forge --url https://www.cardxforge.com/mcp
codex mcp login card-forge
```

### ChatGPT Apps & MCP Connectors
1. Open **ChatGPT -> Settings -> Apps & Connectors -> Create / Add MCP Connector** (or install from the official OpenAI Directory once published).
2. Set the MCP server URL to `https://www.cardxforge.com/mcp` with **OAuth** authentication.
3. Authorize with your Card Forge **Pro**, **Team**, or **Studio** account.

---

## Data Handling & Privacy

- **Where data is sent:** Tool calls connect over HTTPS exclusively to the hosted Card Forge MCP server at `https://www.cardxforge.com/mcp` (operated by AJR Creative LLC).
- **Authentication:** Users sign in via OAuth 2.1 + PKCE (`S256`) with least-privilege scopes (`projects.read`, `projects.write`) or a user-managed Personal Access Token. Zero API keys or credentials are bundled in this plugin.
- **What data is processed:** Only the Card Forge project IDs, template specs, card rows, style rules, optional reference image URLs, and explicit image-generation prompts requested by the user during a session are read or written to the user's own Card Forge workspace.
- **Revocation & deletion:** Users can revoke OAuth grants or Personal Access Tokens at any time from `https://www.cardxforge.com/account/mcp` and review our full [Privacy Policy](https://www.cardxforge.com/privacy) and [Terms of Service](https://www.cardxforge.com/terms).
