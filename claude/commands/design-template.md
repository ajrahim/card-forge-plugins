---
description: Design a new basic, advanced, or reference-image card template in a Card Forge deck
argument-hint: "[project-name-or-id] [basic|advanced] [style-or-reference-url]"
---

Design a new card template in a Card Forge project using the connected `card-forge` MCP server.

1. Inspect the target project (`$1`) via `get_template` (`templateId: "active"`) to learn its bound `fields` and canvas dimensions.
2. Determine the mode from `$2`: `"basic"` (instant structured vector/layered layout) or `"advanced"` (generates a bespoke unlettered AI surface plate + optional die-cut emblem and polishes the full layout).
3. If `$3` contains an HTTPS reference image URL, pass it as `referenceImageUrl` to `design_template` (or if the user attached an image in chat, capture its exact palette, zone proportions, border craft, and mood in `prompt` and optional `referenceProfile`).
4. Call `design_template` (creating a new template by default with `setActive: true`, or pass `targetTemplateId: "active"` if the user asked to replace the current template).
5. Report the new `templateId`, `templateName`, element count, generated assets (if any), and saved `version`, and offer to add conditional faction/rarity `styleRules`.
