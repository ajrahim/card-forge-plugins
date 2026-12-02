---
description: Audit and rebalance card cost-to-stat curves in a Card Forge project
argument-hint: "[project-name-or-id] [balance-rule]"
---

Audit and rebalance the deck in Card Forge using the connected `card-forge` MCP server.

1. Call `list_projects` and resolve `$1` (or ask the user if multiple projects exist and `$1` was omitted).
2. Call `get_project` for the selected project to inspect `version`, `fields`, and `rows`.
3. Evaluate the deck's cost-to-stat curve and synergy outliers using `$2` if provided (otherwise infer the primary cost, attack/power, health/defense, and rarity columns and evaluate stat efficiency by cost tier).
4. Present a clear markdown table of flagged outliers with proposed before/after values and concise balance rationale.
5. Apply approved updates atomically via `apply_project_changes` (`update_card` operations) using the latest `expectedVersion` and a unique `changeId`, then summarize the new saved `version`.
