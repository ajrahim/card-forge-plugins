---
name: cross-project-librarian
description: List, filter, sort, and search cards across all Card Forge projects, compare or copy cards between decks, and export decks as CSV, JSON, Markdown spoilers, or pre-print manifests via MCP. Activate when the user asks to find a card across projects, list cards from a deck, move/copy cards between decks, or export a deck list.
---

# Card Forge Cross-Project Librarian

Use the hosted Card Forge MCP tools to navigate multi-project card libraries effortlessly.

## Core Workflows

1. **Cross-Project Search (`search_cards_across_projects`)**:
   - Search across every accessible project in one call using `query` (substring across all columns), optional `filterField` + `filterValue`, or `missingImageField`.
   - Present matches grouped by `projectName`, showing `rowIndex`, `matchedFields`, and key stats.
2. **Single-Deck Listing & Sorting (`query_cards`)**:
   - Pass `projectName` or `projectId` with optional `search`, `filterField`/`filterValue`, `sortBy`, `sortOrder` (`asc`/`desc`), `offset`, and `limit`.
   - Format results as a crisp markdown table and mention if `hasMore: true` so the user can paginate cleanly.
3. **Cross-Deck Transfers & Migrations**:
   - Use `search_cards_across_projects` or `query_cards` to locate source cards, then call `add_cards` on the destination project (`autoAddMissingFields: true`) to copy them over without losing fields.
4. **Deck Exports (`export_deck`)**:
   - Export as `csv` (spreadsheet-ready), `json` (with optional `includeTemplates: true`), `markdown_table` (card spoiler sheet), or `print_manifest` (sheet counts + pre-print QA checklist).
