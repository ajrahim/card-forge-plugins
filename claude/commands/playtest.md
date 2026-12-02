---
description: Play an interactive sample card game against AI or run Monte Carlo deck simulations
argument-hint: "[project-name-or-id] [play|hand|sim] [optional-opponent-deck]"
---

Launch a grounded Card Forge playtest session using the connected `card-forge` MCP server.

1. Resolve the primary deck (`$1`) and optional opponent deck (`$3`), and map `$2`:
   - `play` (default) -> `simulate_playtest` with `mode: "start_match"`
   - `hand` -> `simulate_playtest` with `mode: "draw_hand"`
   - `sim` -> `simulate_playtest` with `mode: "auto_sim"` (`numGames: 25`)
2. For `start_match`: act as both fair referee and strategic AI opponent. **Keep the AI opponent's hand completely hidden** until played. Display Turn 1 clearly (Life, Mana, Board, Your Hand with numbered cards and abilities) and invite the user to play their turn.
3. For `draw_hand`: show the opening hand, next 5 draws, and curve/mulligan verdict.
4. For `auto_sim`: present win rates, average turns, opening brick rate, MVP cards, and the Game #1 play-by-play highlights, then offer concrete card balance adjustments via `apply_project_changes`.
