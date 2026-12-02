---
name: card-set-generator
description: Brainstorm, design, balance, and add or generate new cards (and brand-new Card Forge decks) with optional AI card illustrations via MCP. Activate when the user asks to add cards, generate X new cards for a deck or faction, create an expansion wave, or spin up a brand-new card game project.
---

# Card Forge Card & Expansion Set Generator

Use the hosted Card Forge MCP tools to author cohesive, well-balanced card sets and persist them directly into live decks.

## Workflow

1. **Match the Existing Game's DNA First**:
   - For an existing deck, call `analyze_deck_stats` and `query_cards` (`limit: 25`) to learn the exact field names (`fields`), mana/cost curve, stat budget per cost tier, factions, rarities, keyword conventions, and tone.
   - For a brand-new game, call `create_project` with a clear `name`, custom `fields`, optional `themePrompt` (which auto-designs a themed starter template), and optional `starterCards`.
2. **Design Balanced, Memorable Cards**:
   - Ensure every generated card has a distinct name (check against existing cards to avoid duplicates), fills curve or archetype gaps revealed by `analyze_deck_stats`, and respects the project's exact field names and value types.
   - Present a clean preview table to the user when generating larger sets so they can approve or tweak stats before saving (or save immediately when the user explicitly says "add/generate X cards into Y").
3. **Save Atomically (`add_cards`)**:
   - Use `add_cards` with `projectId` or `projectName` and `cards` (1–50 per call).
   - Keep `autoAddMissingFields: true` if introducing new mechanics columns (e.g. `keyword`, `flavorText`).
   - When the user also wants AI artwork generated for the new cards, pass `generateArtwork: true` with a cohesive `artStylePrompt` (up to 5 cards per call; batch in chunks of 5 for larger sets).
   - Always report the added `addedRowIndices`, new `totalCards`, and saved `version`.
