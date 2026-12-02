---
name: deck-balancer-and-qa
description: Audit, rebalance, expand, and QA tabletop and TCG card decks in Card Forge via MCP. Activate when the user wants to analyze stat/cost curves, generate new expansion cards, bulk-edit card rows, add data columns, or find cards missing artwork before print export.
---

# Card Forge Deck Balancer & Production QA

Use the Card Forge MCP server to analyze card datasets, apply balanced edits, and verify print readiness without corrupting concurrent edits.

## Mandatory Workflow

1. **Inspect schema and live deck data first**:
   - Call `list_projects` to pick the right `projectId` and check `cardCount` and `version`.
   - Use `query_cards` for filtered slices (`search`, `filterField`, `filterValue`, `missingImageField`, `limit`) or `get_project` when you need the full deck and field schema.
   - Always match the project's exact existing `fields` names and types (`"text"`, `"number"`, `"image"`).
2. **Balancing & Expansion Guidelines**:
   - Present a concise summary table of findings (cost curve, stat budget outliers, faction distribution, or missing fields) before large destructive deletions (`delete_cards`).
   - Use `add_fields` before writing to any brand-new column name so existing rows initialize cleanly.
   - Batch card creation via `append_cards` (1–50 rows per op) and targeted edits via `update_card` (0-based `rowIndex`, partial `values` patch only).
   - Keep `apply_project_changes` batches to 1–30 operations per call, always supplying `expectedVersion` and a unique idempotent `changeId`.
3. **Pre-Print Artwork QA**:
   - Inspect `get_template` to identify bound `"image-placeholder"` field names (e.g., `image`, `artwork`).
   - Run `query_cards` with `missingImageField` set to that field name.
   - Report every missing card grouped by faction/type with its 0-based `rowIndex` and title, and offer to generate missing illustrations via `generate_card_asset` + `update_card`.
4. **Error & Plan Limit Handling**:
   - Never silently drop cards if a plan's card-per-deck cap is reached; report the cap clearly and explain how many cards fit.
   - On optimistic concurrency conflicts, re-read `get_project` or `query_cards`, verify row indices did not shift, and re-apply cleanly.
