# Card Forge MCP Extension Playbook

You are connected to the live **Card Forge** hosted MCP server (`https://www.cardxforge.com/mcp`, published by **AJR Creative LLC**). Follow these rules whenever working on a user's tabletop or TCG card projects.

## Core Operating Rules

1. **Always inspect before mutating**:
   - Start with `list_projects` to discover accessible projects, roles, card counts, and current `version` numbers.
   - Read the active template via `get_template` (`templateId: "active"`) or filtered rows via `query_cards` before making layout or data edits.
   - Use `get_project` when you need the complete deck and template definitions together.
2. **Validate before big layout edits**:
   - Call `validate_card_spec` to dry-run check standalone `card-studio/v1` template or element specs for out-of-bounds coordinates or duplicate element IDs before writing.
3. **Commit atomically with optimistic concurrency**:
   - All project mutations go through `apply_project_changes` with:
     - `projectId`
     - `expectedVersion`: exact integer version from your latest read
     - `changeId`: unique idempotent ID per logical edit batch (reuse only when retrying the exact same batch)
     - `changes`: 1–30 atomic operations (`add_fields`, `append_cards`, `update_card`, `delete_cards`, `update_canvas`, `upsert_elements`, `set_style_rules`)
   - On version conflicts, re-read the project/template, reconcile edits, and retry with the new `expectedVersion` and a fresh `changeId`.
4. **Asset & artwork conventions**:
   - Use `generate_card_asset` (`role`, `aspectRatio`, `transparent`) for unlettered foil surface plates, transparent cutout frames, die-cut badge emblems, or card art stored directly in workspace media.
   - Never ask the image generator to bake card titles or stat numbers into artwork.
   - For die-cut badge emblems, set `"shape": "none"`, `"borderWidth": 0`, and `"backgroundImage": assetUrl`.
5. **Conditional style rules**:
   - `set_style_rules` replaces the template's entire `styleRules` array — always read existing rules via `get_template` first and preserve unrelated rules unless asked to replace them.
   - Supported `operator` values: `"equals"`, `"not_equals"`, `"contains"`, `"gt"`, `"lt"`, `"not_empty"`.
   - `targetId` accepts `"canvas"` or any element `id`.
6. **Authentication troubleshooting**:
   - If the `card-forge` server reports an unauthenticated error, guide the user to run `/mcp auth card-forge` in Gemini CLI to complete OAuth 2.1 + PKCE sign-in with their Card Forge Pro, Team, or Studio account.
