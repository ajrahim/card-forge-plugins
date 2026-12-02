---
description: Add specific new cards to a Card Forge project or deck
argument-hint: "[project-name-or-id] [cards-to-add]"
---

Add cards directly into a Card Forge project using the connected `card-forge` MCP server.

1. Resolve the target project (`$1`) via `list_projects` / `query_cards` (`limit: 5`) to inspect its exact field schema (`fields`) and existing naming style.
2. Structure the requested cards (`$2`) into clean row objects matching the deck's exact field names and numeric/text types.
3. Call `add_cards` with `projectId` (or `projectName`), `cards`, and `autoAddMissingFields: true`.
4. Report the added card count, `addedRowIndices`, any newly created fields, and the new saved `version`.
