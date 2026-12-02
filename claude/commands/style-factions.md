---
description: Configure conditional faction or rarity style rules on the active Card Forge template
argument-hint: "[project-name-or-id] [field-name]"
---

Create or refine data-driven conditional `styleRules` on a Card Forge template using the connected `card-forge` MCP server.

1. Call `list_projects` and select the target project matching `$1`.
2. Call `get_template` (`templateId: "active"`) and `query_cards` to inspect existing element IDs, existing `styleRules`, and all distinct values of `$2` (defaulting to a faction, class, or rarity field).
3. Design cohesive, accessible color palettes, border accents, badge fills, and glow overrides per distinct value while preserving legibility of bound text.
4. Preserve unrelated existing `styleRules` unless the user asks to replace all rules, then apply atomically via `apply_project_changes` (`set_style_rules`) using the exact `expectedVersion` and a unique `changeId`.
5. Report the updated `version` and summarize each rule added or updated.
