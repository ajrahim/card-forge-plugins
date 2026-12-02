# Card Forge MCP Workspace Context

You are connected to **Card Forge** (`https://www.cardxforge.com/mcp`), a tabletop & TCG card template and deck design studio with **14 MCP tools**.

## Core Operating Rules
1. **Inspect before editing**:
   - Call `list_projects` to discover projects, template lists, card counts, roles, and versions.
   - Use `query_cards` (accepts `projectId` or `projectName`, plus `search`, `filterField`, `sortBy`, `offset`, `limit`) to browse a deck, `search_cards_across_projects` to search across all decks, `analyze_deck_stats` for quantitative curves/outliers/binding QA, and `export_deck` for CSV/JSON/Markdown spoilers or `print_manifest` checks.
2. **Add & Generate Cards (`add_cards` / `create_project`)**:
   - Use `add_cards` to insert 1–50 cards in one step (`autoAddMissingFields: true`), with optional `generateArtwork: true` (up to 5 cards per call) and `artStylePrompt`.
   - Use `create_project` to spin up brand-new games with custom fields, themed starter templates, and starter cards.
3. **Design Templates (`design_template` / `generate_card_asset` / `validate_card_spec`)**:
   - Use `design_template` with `mode: "basic"` (instant layered layout) or `mode: "advanced"` (bespoke unlettered AI surface plate + polished layout), optionally styled from `referenceImageUrl` or `referenceImageDataUrl`.
   - For individual foil plates, transparent frames, die-cut badges, or illustrations, call `generate_card_asset` with unlettered visual descriptions.
4. **Atomic Mutations (`apply_project_changes`)**:
   - Supports 1–30 atomic ops (`add_fields`, `append_cards`, `update_card`, `delete_cards`, `create_template`, `duplicate_template`, `rename_template`, `delete_template`, `set_active_template`, `update_canvas`, `upsert_elements`, `set_style_rules`) guarded by `expectedVersion` and a unique `changeId`.
   - On version conflicts, re-read the project and retry with the latest `expectedVersion` and a fresh `changeId`.
5. **Playtesting (`simulate_playtest`)**:
   - Use `mode: "start_match"` for live Player-vs-AI games (never reveal the AI's hidden hand!), `mode: "draw_hand"` for opening-hand curve checks, and `mode: "auto_sim"` for 1–100 AI-vs-AI Monte Carlo simulations.
