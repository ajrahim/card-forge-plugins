---
name: deck-balancer-and-qa
description: Audit, rebalance, and QA tabletop and TCG card decks in Card Forge via MCP. Activate when the user wants statistical cost/stat curve analysis, outlier detection, pre-print artwork and binding checks, bulk card rebalancing, or print-sheet estimates.
---

# Card Forge Deck Balancer & Production QA

Use the Card Forge MCP server to run deep balance analytics, apply safe rebalances, and verify print readiness before export.

## Mandatory Workflow

1. **Start with `analyze_deck_stats`**:
   - Call `analyze_deck_stats` (by `projectId` or `projectName`) to immediately inspect numeric curves/histograms (cost, attack, health), faction/rarity distributions, artwork coverage, duplicate card names, z-score stat-efficiency outliers, and broken template bindings without overloading context.
   - Use `query_cards` (with `sortBy`, `filterField`, `search`, `offset`, `limit`) to inspect specific cards flagged by the audit.
2. **Present Findings Before Destructive Changes**:
   - Show a concise markdown table of flagged outliers with current stats, proposed stats, and design rationale before applying large updates or deletions (`delete_cards`).
   - Reconcile optimistic concurrency (`expectedVersion`) and use a fresh `changeId` for every logical `apply_project_changes` batch.
3. **Pre-Print Readiness QA (`export_deck`)**:
   - Call `export_deck` with `format: "print_manifest"` to verify `printReady`, 9-up US Letter / 69-up Tabletop Simulator sheet estimates, missing artwork counts, out-of-bounds template layers, and broken bindings.
   - Call `query_cards` with `missingImageField` to list every card lacking art by 0-based `rowIndex`, and offer to generate missing illustrations via `generate_card_asset` + `apply_project_changes`.
