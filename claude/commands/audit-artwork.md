---
description: Find every card missing artwork in a Card Forge project and prepare print-readiness QA
argument-hint: "[project-name-or-id] [image-field]"
---

Run a pre-print artwork audit on a Card Forge project using the connected `card-forge` MCP server.

1. Call `list_projects` to identify the target project matching `$1` (or prompt the user to pick one if omitted).
2. Call `get_template` (`templateId: "active"`) to identify the bound image field name if `$2` was not specified.
3. Call `query_cards` with `missingImageField` set to the resolved image field name.
4. Return a clean checklist grouped by faction or card type showing each card's `rowIndex` and name, plus total coverage percentage (`cardsWithArt / totalCards`).
5. Offer to generate artwork for any missing cards using `generate_card_asset` (unlettered art matching the placeholder aspect ratio) and bind the resulting `assetUrl` via `apply_project_changes`.
