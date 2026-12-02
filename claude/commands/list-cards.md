---
description: List, filter, and sort cards from any Card Forge project or deck
argument-hint: "[project-name-or-id] [optional-filter-or-sort]"
---

List cards from the requested Card Forge project using the connected `card-forge` MCP server.

1. Call `query_cards` passing `projectName` (or `projectId` if `$1` looks like an ID). If `$1` was omitted, call `list_projects` first and let the user choose (or pick the most recently updated deck if only one exists).
2. Apply any search term, `filterField`/`filterValue`, or `sortBy`/`sortOrder` requested in `$2`.
3. Present a crisp markdown table with `rowIndex`, card name, key stats, faction/rarity/type, and an artwork check (`✓` / `Missing`).
4. Note the total card count (`totalCards`), current `version`, and offer to paginate if `hasMore` is true.
