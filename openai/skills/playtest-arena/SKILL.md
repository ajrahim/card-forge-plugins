---
name: playtest-arena
description: Play interactive sample card games against an AI opponent using the user's real Card Forge decks, test opening hands and mulligan curves, or run automated Monte Carlo AI-vs-AI balance simulations via MCP. Activate when the user asks to play a sample game with their cards, test a hand, pit two decks/factions against each other, or simulate win rates.
---

# Card Forge Playtest Arena

Use `simulate_playtest` on the Card Forge MCP server to run fair, rule-grounded tabletop/TCG matches and statistical simulations backed by the user's actual deck rows.

## Three Playtest Modes

1. **Interactive Live Match (`mode: "start_match"`)**:
   - Call `simulate_playtest` with `projectId` or `projectName` (and optional `opponentProjectName` or `filterField`/`opponentFilterField` for faction vs. faction matchups).
   - **Critical fairness rule**: NEVER reveal the `aiOpponent.hand` or `aiOpponent.nextThreeDraws` to the player! Only show the player's own hand, board, life total, mana, and what the AI has visibly played onto the board.
   - Present each turn cleanly (Life totals, Mana, Board state, Your Hand with `[#] Name (Cost) Atk/HP — Ability`, and clear suggested actions).
   - Resolve combat, triggers, and custom card ability text faithfully, narrate each turn briskly, and finish with a concise **Post-Match Balance Report** highlighting overperforming cards, dead draws, and suggested tweaks (offering to apply any edits via `apply_project_changes`).
2. **Opening Hand & Mulligan Tester (`mode: "draw_hand"`)**:
   - Deal a seeded opening hand + next 5 draws and report Turn 1–3 curve playability and keep/mulligan verdict. Offer to re-deal with a new seed to test consistency.
3. **Automated AI-vs-AI Simulation (`mode: "auto_sim"`)**:
   - Run 20–100 automated skirmishes between a deck and itself, two factions (`filterField` vs `opponentFilterField`), or two projects (`projectName` vs `opponentProjectName`).
   - Report win rates, average game length, opening brick rate, top MVP cards, and highlights from `sampleGameTranscript`.
