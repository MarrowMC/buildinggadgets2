# Building Gadgets 2 (Unofficial Marrow Port)

An **unofficial, clean-room Marrow port** of [Building Gadgets 2](https://github.com/Direwolf20-MC/BuildingGadgets2) (`v26.1.2.4`, commit `31f3a1bdde70ad01cbd72ac4d76096c9c4af5b1e`, MIT) written from scratch in Blood for standalone, unmodified vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with Direwolf20 or the upstream Building Gadgets 2 contributors. Credit and thanks to Direwolf20 and all upstream contributors; see [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Current Status: `BLOCKED_ON_CORE` (Untagged)

The full working slice is implemented and tested on Marrow `snap-bb690a97` (`26.4.1`), and kept **untagged** pending 5 additive Marrow core primitives (see [`PARITY.md`](PARITY.md)):

- **`GAP-BG2-01` (P0):** `BlockEntity` NBT save/restore and `Block.UPDATE_SKIP_BLOCK_ENTITY_SIDEEFFECTS` (`256`) for Cut & Paste and Redprints. Until then, Cut & Paste leaves block entities untouched in the world so contents are never spilled or lost.
- **`GAP-BG2-02` (P0):** `Ui.get_clipboard` and clipboard payloads larger than `16 KiB` for Template Manager `Copy`/`Paste`. `Copy` works up to `16 KiB`; `Paste` fails closed with a clear status message (the BG2 + legacy BG1 JSON/SNBT/gzip codec with decompression-bomb guards is already complete and tested).
- **`GAP-BG2-03` (P0):** In-world translucent textured `BlockStateModel` rendering (`Gpu.world_block_draw` / retained `block_scene_*`) and in-GUI 3D `BlockState` scene preview (`Ui.block_scene`). Until then, previews use `BlockAppearance` face-shaded translucent geometry, `Gpu.world_item_draw` for `GROW`/`SQUISH`, and an interactive orbit/pan/zoom voxel preview in the Template Manager.
- **`GAP-BG2-04` (P1):** `BlockState` `canSurvive`, `rotate`/`mirror`, `updateFromNeighbourShapes`, `roll_block_loot` returning `LootStack[]` (for exact Silk Touch cost and routing Exchanging drops to bound inventories), and `EnvironmentAttributes.WATER_EVAPORATES` for custom dimensions.
- **`GAP-BG2-05` (P2):** Per-item enchantment exclusion so `gadget_exchanging` accepts `minecraft:silk_touch` while rejecting `minecraft:fortune`, plus `MBLX_FULL_SHADE_BRIGHTNESS` for `render_block`.

## Included Content

- **5 Gadgets:** Building Gadget, Exchanging Gadget, Copy Paste Gadget, Cut Paste Gadget, Destruction Gadget (with canonical `marrow:energy`, HSV `marrow:bar`, and `MITX_FLAG_NO_REEQUIP_ANIM`).
- **2 Blocks:** Template Manager (2-slot container, `PortBus` `.PortIo` item capability, persistent `MCP1` slots, drops on break) and Render Block (transient animation block, no item).
- **2 Template Items:** Template (created from paper in the Template Manager; sneak-right-click for Material List) and Redprint (Creative/admin-only, consumed on load into a Cut Paste Gadget).
- **11 Modes:** Build to Me, Grid, Horizontal Row, Horizontal Wall, Stairs, Surface, Vertical Column, Vertical Wall, Copy, Cut, Paste.
- **7 Screens (native Minecraft `kit_vanilla` pixel-art UI):** Mode & Settings menu, Destruction, Copy/Cut Adjust Selection, Paste Adjust Placement, Material List (6 sort modes), Template Manager, and Config (`OPEN_CONFIG`).
- **4 Keybinds:** `G` Settings Menu (tap-to-toggle or hold-to-close), `U` Undo, `H` Anchor, `R` Cycle Range (`1..15`).
- **Commands:** `/buildinggadgets2 redprints list` (all players), `remove <name>` (admin level 3), `give <name> <targets>` (admin level 3).
- **6 Shaped Recipes, 6 Advancements, 2 Loot Tables, 3 Tags, 1 Sound (`beep`), 5 Locales** (`en_us`, `fr_fr`, `ja_jp`, `tr_tr`, `zh_cn`).

## Energy & Standalone Play

Gadgets default to upstream FE capacities and per-block costs (`50` FE, `100` FE for Exchanging) stored in Marrow's canonical `marrow:energy` component. When playing standalone without an energy-charging mod, open the mod's Config screen (via Mod Menu) and click **Free (0 FE)**, or set `buildinggadgets2.power.<gadget>.baseCost = 0` in config.

## License & Clean-Room Note

MIT License ([`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)). Three upstream client GUI files (`ModeRadialMenu.java`, `PasteGUI.java`, `TemplateManagerGUI.java`) carry Psi License / GNU GPL v2 adaptation headers; their bodies were strictly quarantined (never read or copied) and all Marrow screens are written from scratch in Blood. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).