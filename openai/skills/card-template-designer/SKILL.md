---
name: card-template-designer
description: Design, inspect, validate, and update Card Forge card templates (basic, advanced with AI foil plates/emblems, or inspired by a reference image), manage multiple templates per deck, generate transparent die-cut assets, and author conditional style rules via MCP. Activate when the user wants to design a new card template, restyle a deck from an image reference, adjust layers/typography, or configure faction/rarity style rules.
---

# Card Forge Template Designer

Use the hosted Card Forge MCP server (`https://www.cardxforge.com/mcp`) to design brand-new card templates or refine existing layouts safely and atomically.

## Designing a New Template (`design_template`)

1. **Choose the right mode**:
   - **`mode: "basic"`**: Fast, structured multi-layer card template bound to the project's actual fields. Works immediately with zero external image API keys.
   - **`mode: "advanced"`**: Generates a bespoke unlettered AI surface plate (and optional die-cut transparent badge emblem via `generateBadgeEmblem: true`) using the user's configured image keys, wires it into the canvas, and polishes spacing/alignment automatically.
   - **Reference Image Styling**: Pass `referenceImageUrl` (public HTTPS raster image) or `referenceImageDataUrl` (or describe the reference image the user attached in chat) so Card Forge extracts the exact palette, luminance zones, warmth, metallic trim, and mood into the new template.
2. **Create vs. Update**:
   - Omit `targetTemplateId` to add a brand-new template alongside existing ones (sets it active by default via `setActive: true`).
   - Pass `targetTemplateId: "active"` (or a specific template ID) to redesign an existing template in place.
   - Pass `dryRun: true` first whenever the user wants to inspect or tweak coordinates before saving.

## Managing Multiple Templates & Precision Layer Edits

1. **Inspect first**: Call `list_projects` and `get_template` (`templateId: "active"`) to retrieve current `version`, `canvas`, `elements`, `styleRules`, and `fields`.
2. **Canvas & layer contract**:
   - Keep elements inside `canvas.width` × `canvas.height` with safe margins (`16px`–`24px`).
   - Supported types: `"shape"`, `"image-placeholder"`, `"text"`, `"badge"`, `"image"`, `"group"`.
   - Bind text/badge/image slots to real project `fields` names (or `{field}` interpolation) and maintain clean `zIndex` ordering (`backdrop < artwork < frame < text/badges`).
3. **Custom AI artwork assets (`generate_card_asset`)**:
   - Use `role: "surface_plate"`, `"frame_overlay"`, `"art_frame"`, `"banner_plaque"`, `"badge_emblem"`, `"watermark"`, or `"illustration"`.
   - Always prompt for **unlettered** physical materials with zero embedded text or digits.
   - For die-cut badges using a transparent emblem, set `"shape": "none"`, `"borderWidth": 0`, `"fill": "transparent"`, and `"backgroundImage": assetUrl`.
4. **Dry-run & atomic commit**:
   - Validate hand-built specs with `validate_card_spec`.
   - Commit via `apply_project_changes` (`create_template`, `duplicate_template`, `rename_template`, `delete_template`, `set_active_template`, `update_canvas`, `upsert_elements`, `set_style_rules`) with exact `expectedVersion` and a unique `changeId`.
   - Always read existing `styleRules` before calling `set_style_rules`, because it replaces the full array on the target template.
