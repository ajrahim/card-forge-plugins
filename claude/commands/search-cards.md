---
description: Search for a card, keyword, faction, or mechanic across all Card Forge projects
argument-hint: "[search-query] [optional-field=value]"
---

Search across all accessible Card Forge projects using the connected `card-forge` MCP server.

1. Call `search_cards_across_projects` with `query: "$1"` (and parse `filterField` / `filterValue` if `$2` specifies `field=value`, or `missingImageField` if searching for missing artwork).
2. Group results cleanly by `projectName`, displaying each card's `rowIndex`, `matchedFields`, and key stats in a compact markdown table.
3. Report how many projects were scanned (`projectsScanned`) and offer to edit, inspect, or copy any matched card into another deck via `add_cards`.
