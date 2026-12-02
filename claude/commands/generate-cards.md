---
description: Design, balance, and generate new cards (with optional AI artwork) for a Card Forge deck
argument-hint: "[project-name-or-id] [count] [theme-or-faction]"
---

Generate balanced new cards for a Card Forge project using the connected `card-forge` MCP server.

1. Call `analyze_deck_stats` and `query_cards` (`limit: 20`) on `$1` (or call `list_projects` if omitted) to learn the schema, mana/cost curve, stat budget per cost tier, factions, rarities, and existing card names.
2. Design `$2` (default `5`) original, non-duplicate cards matching `$3` (or filling curve/archetype gaps discovered by `analyze_deck_stats`).
3. Present a concise preview table of the generated cards (name, cost, stats, ability/text, rarity/faction).
4. Persist them with `add_cards` (`autoAddMissingFields: true`). If the user asked for artwork as well, pass `generateArtwork: true` with a cohesive `artStylePrompt` (batching up to 5 cards per call).
5. Report the added row indices, new `totalCards`, and saved `version`.
