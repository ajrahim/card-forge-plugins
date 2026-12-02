---
name: card-template-designer
description: Design, inspect, validate, and update Card Forge card templates, element layers, die-cut artwork assets, and conditional style rules using the Card Forge MCP server. Activate when the user wants to design a card layout, adjust typography/frames/badges, generate card art or die-cut icons, or configure faction/rarity style rules in Card Forge.
---

# Card Forge Template Designer

Use the hosted Card Forge MCP server (`https://www.cardxforge.com/mcp`) to inspect and update card templates safely and atomically.

## Mandatory Workflow

1. **Always inspect before editing**:
   - Call `list_projects` first to identify the target `projectId` and confirm `role` and current `version`.
   - Call `get_template` with `{ projectId, templateId: "active" }` (or a specific `templateId`) to retrieve the current `version`, `canvas`, `elements`, `styleRules`, and `fields`.
2. **Respect the Card Forge canvas & layer contract**:
   - Keep every element inside the card canvas bounds (`canvas.width` x `canvas.height`, preserving safe margins of at least `16px`–`24px`).
   - Supported element types: `"shape"`, `"image-placeholder"`, `"text"`, `"badge"`, `"image"`, and `"group"`.
   - Use `binding` on `"text"`, `"badge"`, and `"image-placeholder"` elements to connect directly to project `fields` names (or `{field}` interpolation in text).
   - Ensure every layer has a unique `id` and an intentional `zIndex` hierarchy (backdrop `<` artwork `<` frame `<` text/badges).
3. **Generate commercial-grade assets when visual polish is requested**:
   - Use `generate_card_asset` with `{ projectId, prompt, role, aspectRatio, transparent }` to generate unlettered surface plates, transparent cutout frames, die-cut badge emblems, or card illustrations saved to workspace media.
   - Always prompt for **unlettered** artwork with no embedded text or numbers so live data bindings stay crisp.
   - For die-cut badges using a generated transparent emblem, set `"shape": "none"`, `"borderWidth": 0`, and `"backgroundImage": assetUrl`.
4. **Dry-run complex template specs before committing**:
   - When constructing or restructuring multiple layers, call `validate_card_spec` first and resolve any out-of-bounds, overlapping, or duplicate-ID warnings.
5. **Commit atomically with optimistic concurrency**:
   - Call `apply_project_changes` with `projectId`, `expectedVersion`, a unique `changeId`, and 1–30 atomic `changes`.
   - On version conflict, re-read via `get_template` or `get_project`, reconcile your changes, and retry with the latest `expectedVersion` and a fresh `changeId`.
