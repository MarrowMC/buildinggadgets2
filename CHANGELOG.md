# Changelog

## 2026-12-28 v0.0.3

### Highlights

- Gadgets take and return a full bucket when they are bound to a tank. Before, they used only 1/81 of a bucket. ([#9](https://github.com/MarrowMC/buildinggadgets2/pull/9))

**Full Changelog**: https://github.com/MarrowMC/buildinggadgets2/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

- Standalone builds and registry packs now automatically bundle common `#c:*` tags so all 6 crafting recipes work out of the box without passing `--include-c-tags`.

### Packaging & Recipes

#### Bug fixes

- Added `include_c_tags: true` to `marrow.blood` so standalone `marrow fuse` and registry `.clot` builds include the 320 `c:*` tags referenced by the Building, Exchanging, Copy Paste, Cut Paste, Destruction, and Template Manager shaped recipes (`#c:ingots/iron`, `#c:dusts/redstone`, `#c:gems/lapis`, `#c:gems/diamond`, `#c:gems/emerald`, `#c:ender_pearls`).

## 2026-12-26 v0.0.1

### Highlights

- Initial unofficial, clean-room Marrow port of `Direwolf20-MC/BuildingGadgets2` `v26.1.2.4` (`31f3a1bd`, MIT) for standalone vanilla Minecraft `26.4.1`, written from scratch in Blood (requires Marrow `v0.3.9+` / post-`v0.3.8` `main` `0784086b+`, `SDK_SCHEMA_HASH` `0x1979CAB093B1DAB5`).
- Full functional parity (`59/59` applicable rows in `PARITY.md`, `1` `n/a` for optional external mods): all 5 gadgets, 2 blocks, Template and Redprint, 11 modes, 6 textured `RenderBlock` animations, 7 native Minecraft screens, 2 MiB clipboard import/export, `BlockEntity` NBT relocation, 6 shaped recipes, 4 keybinds, `/buildinggadgets2 redprints`, `beep.ogg`, 11 config keys, and 5 locales.

### Gadgets & Building Mechanics

#### Improvements

- Added Building, Exchanging, Copy Paste, Cut Paste, and Destruction Gadgets with canonical unwrapped `MCP1` `marrow:energy`, HSV energy bars (including untouched 9-byte `marrow:energy` stacks), and no re-equip bob.
- Added all 11 building/exchanging/copy/cut/paste modes, 7 toggleable settings, `1..15` range, anchor, 10-entry anti-dupe undo stack, `DENY_PROPERTIES` cleaning, and upstream-paced multi-tick server build queues.
- Added full `BlockEntity` NBT relocation (including item/block components, up to `2 MiB` per block entity) for Cut Paste and Redprints using `WorldRead.block_entity_nbt`, `WorldWrite.set_block_entity_nbt`, and `SET_BLOCK_SKIP_BE_SIDEEFFECTS` (zero item spill, reload-safe, atomic single-paste). Operator-only (`onlyOpCanSetNbt`, such as command blocks) and oversized block entities fail closed and stay untouched in the world.
- Added `WorldRead.block_can_survive` checks across preview, enqueue, single-retry `BuildJob` execution, and `RenderBlock` finalization (dropping paid items when support vanishes), plus `EnvironmentAttributes.WATER_EVAPORATES` for the Nether and custom dimensions.
- Added `WorldRead.block_state_transform` for 90-degree clockwise rotation (vanilla and modded states) and `WorldRead.block_update_shape` on `RenderBlock` finalization (such as converting orphaned double-chest halves to `single`).
- Added `WorldWrite.roll_block_loot` for exact Silk Touch placement costs and Exchanging Gadget drops routed to a bound inventory (vanilla containers or Marrow `PortBus`) first, then the player inventory, then the player's feet.
- Added `WorldWrite.item_set_enchant_filter` on the Exchanging Gadget to deny `minecraft:fortune` (primary and supported) while allowing `minecraft:silk_touch`.
- Added `MBLX_FULL_SHADE_BRIGHTNESS` on `buildinggadgets2:render_block`, and protected in-flight cut `BlockEntity` NBT by cancelling premature breaks and immediately materializing the target block with its NBT restored.
- Added bound-inventory support (same-dimension and cross-dimension, vanilla containers and `PortBus`), nested shulker box and bundle extraction, and `1000 mB` water/lava fluid handling.

#### Bug fixes

- Fixed Cut Paste Gadgets retaining a stale `copy_uuid` after all cut blocks were pasted, which previously triggered an unnecessary overwrite-confirmation click on the next cut.
- Fixed unwrapped `MCP1` encoding so gadget HSV energy bars render accurately in vanilla slots and inside the Template Manager (#1).

### Rendering, UI & Templates

#### Improvements

- Added textured, biome-tinted `BlockStateModel` and `FluidModel` in-world ghost previews via `Gpu.world_block_draw` (Building/Exchanging) and retained `Gpu.block_scene_{upsert,draw,free}` (Copy/Cut Paste, up to `100,000` blocks, depth-biased with depth writes enabled), plus red missing-item/energy overlays and 3D selection/anchor/bound-inventory wireframes.
- Added all 6 `RenderBlock` animations (`Grow`, `Fade` with neighbor culling, `Squish`, UV-clipped `Grow Up`, bottom-up UV-clipped `Rise Up`, and `Snap` with block particle bursts) via `Gpu.world_block_draw`.
- Added interactive orbit, pan, and zoom 3D textured preview inside the Template Manager via `Ui.block_scene` (`PictureInPictureRenderer`), plus 2 MiB chunked clipboard `Copy` and `Paste` (`Ui.set_clipboard_large` / `Ui.get_clipboard`) supporting BG2 JSON/SNBT and legacy BG1 base64/gzip NBT with decompression-bomb guards and server-side sanitization.
- Added 7 clean-room native Minecraft pixel-art screens (`kit_vanilla`): Mode & Settings menu, Destruction, Copy/Cut Adjust Selection, Paste Adjust Placement, Material List (6 sort modes), Template Manager (with `.PortIo` item capability), and Config (`OPEN_CONFIG`, including a `Free (0 FE)` preset for standalone play).
- Added left-flipping notched item tooltips in the Template Manager so hovered slot tooltips (such as `Template` / `Name: ...`) keep full metadata and never get occluded by the `Ui.block_scene` preview well (tracking `MarrowMC/marrow#794` and `#807`).

### Credits & Licensing

- Credit and thanks to Direwolf20 and all upstream `BuildingGadgets2` contributors (MIT). Three upstream GUI files with Psi License / GPL v2 headers (`ModeRadialMenu.java`, `PasteGUI.java`, `TemplateManagerGUI.java`) were strictly quarantined (bodies never read) and replaced with clean-room Blood implementations.
