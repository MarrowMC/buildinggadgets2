# Building Gadgets 2 Parity Manifest

- **Upstream:** `https://github.com/Direwolf20-MC/BuildingGadgets2`
- **Pinned tag / branch:** `v26.1.2.4` (`main`)
- **Pinned commit SHA:** `31f3a1bdde70ad01cbd72ac4d76096c9c4af5b1e` (2026-12-02)
- **Upstream license:** MIT (`LICENSE` blob `86774466b55cb9a8341682720c411757316eeedd`)
- **Target:** Standalone Marrow (`snap-bb690a97`, `567` opcodes, `sdk_schema_hash = 0xEFD215AE648041DD`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Port status:** `BLOCKED_ON_CORE` (untagged; 5 additive Marrow core gaps `GAP-BG2-01..05`, `0` new primary `HOOK_*` bits)
- **Resource namespace:** `buildinggadgets2` (exact upstream match)

Status legend: `done` = implemented and verified; `blocked:GAP-BG2-XX` = blocked on a missing Marrow core primitive (working fail-closed or partial slice noted honestly); `n/a` = optional external mod integration not applicable to standalone vanilla.

## 1. Blocks & Block Entities (2 / 2)

| ID | Upstream Properties / Behavior | Status | Notes |
| --- | --- | --- | --- |
| `buildinggadgets2:render_block` | Strength `20.0`, no `BlockItem`, `noOcclusion`, `propagatesSkylightDown = true`, `getShadeBrightness = 1.0`, immovable, transient BE (`20` ticks, `40` for `SNAP`), persists across reload, drops paid target on break | `blocked:GAP-BG2-05` | Block, `MBLX_PROPAGATES_SKYLIGHT`, `PUSH_IMMOVEABLE`, no `BlockItem`, tick/finalize/reload/break-refund all `done`. `getShadeBrightness = 1.0f` on non-`BLK_AIR` blocks needs `MBLX_FULL_SHADE_BRIGHTNESS` (minor). |
| `buildinggadgets2:template_manager` | Strength `2.0`, `HORIZONTAL_FACING`, paired `BlockItem`, 2-slot BE (slot 0: Copy/Cut gadget max 1; slot 1: paper/template/redprint max 1), drops contents on break, persists across reload, `PortBus` item capability (`.PortIo`) | `done` | Registered with `STATE_FACING`, `PORT_FLAG_DYNAMIC` `.PortIo`, full `MCP1` persistence in `BG2W` v1, drops on break, auto-registers if placed via `/setblock`. |

## 2. Items & Creative Tab (8 / 8 items, 1 / 1 tab)

| ID | Upstream Properties / Behavior | Status | Notes |
| --- | --- | --- | --- |
| `buildinggadgets2:template_manager` | `BlockItem`, stack `64`, in BG2 tab | `done` | `ITEM_BLOCK_ITEM`. |
| `buildinggadgets2:gadget_building` | Stack `1`, FE `500,000` / `50`, HSV bar when `< max`, no re-equip bob, sneak-RMB select/bind, RMB build | `done` | Uses `marrow:energy`, `marrow:bar`, `MITD` `BAR_VIS_NOT_FULL`, `MITX_FLAG_NO_REEQUIP_ANIM`. |
| `buildinggadgets2:gadget_exchanging` | Stack `1`, FE `500,000` / `100`, `enchantable(3)`, `#minecraft:enchantable/mining_loot`, allows Silk Touch, denies Fortune (`isPrimaryItemFor`), HSV bar, no re-equip bob | `blocked:GAP-BG2-05` | `enchantability: 3` and `mining_loot` tag `done`; denying `minecraft:fortune` without clobbering vanilla `fortune.json` needs per-item enchantment exclusion. |
| `buildinggadgets2:gadget_copy_paste` | Stack `1`, FE `1,000,000` / `50`, Copy (free) & Paste (build or replace/void), HSV bar, no re-equip bob | `done` | Full `MCP1` + `BG2Data` storage and sync. |
| `buildinggadgets2:gadget_cut_paste` | Stack `1`, FE `5,000,000` / `50` (checked on cut, charged on paste), Cut & Paste (default `paste_replace = true`), moves `BlockEntity` NBT | `blocked:GAP-BG2-01` | Non-BE cut/paste, atomic single-paste consumption, and crash/reload safety are `done`. `BlockEntity` blocks fail closed (left untouched in world) until `block_entity_nbt` + `SET_BLOCK_SKIP_BE_SIDEEFFECTS` land. |
| `buildinggadgets2:gadget_destruction` | Stack `1`, FE `2,000,000` / `50`, voids blocks, sneak-RMB opens `DestructionGUI`, undo restores voided blocks for free | `done` | Refuses unbreakable, `render_block`, `#buildinggadgets2:deny`, and BEs (unless `affect_tiles`). Single-use undo. |
| `buildinggadgets2:template` | Stack `1`, aqua `Name: %s` tooltip, sneak-RMB opens `MaterialListGUI` | `done` | Created from `minecraft:paper` in Template Manager. |
| `buildinggadgets2:redprint` | Stack `1`, red `Name: %s` tooltip, Creative/admin-only (no recipe), stores blocks + TE data, consumed on load into `gadget_cut_paste` | `blocked:GAP-BG2-01` | Item, tooltip, Template Manager save/load (consumes on load, rejects `CopyPaste`), and `/buildinggadgets2 redprints` commands are `done`; TE NBT payload awaits `GAP-BG2-01`. |
| Tab `buildinggadgets2:buildinggadgets2` | Icon `gadget_building`, all 8 items in upstream `Registration` order | `done` | `add_creative_tab_with_icon`. |

## 3. Modes (11 / 11)

| Mode ID | Gadgets | Status | Notes |
| --- | --- | --- | --- |
| `build_to_me` | Building (default) | `done` | Clamped to `32`, respects `place_on_top` (eye Y vs block Y). |
| `grid` | Building, Exchanging | `done` | Exact `(range+1)*7/5` bounds and `((r-2)%6)+2` stride. |
| `horizontal_row` | Building, Exchanging | `done` | Forward for build, CW centered for exchange, `connected_area` BFS. |
| `horizontal_wall` | Building | `done` | Y-face square and side-face spine-checked extension. |
| `stairs` | Building | `done` | Below-feet horizontal, far-below invert, above-head down, `place_on_top`. |
| `surface` | Building, Exchanging (default) | `done` | `fuzzy` and `connected_area` BFS. |
| `vertical_column` | Building, Exchanging | `done` | Y-face build vs player-facing exchange, side-face centered, `connected_area`. |
| `vertical_wall` | Building | `done` | `UP`/`DOWN` and horizontal-face wall bounds. |
| `copy` | Copy Paste (default) | `done` | `maxAxis = 500`, `maxSize = 100,000`, `betweenClosed` order, cleans `DENY_PROPERTIES`. |
| `cut` | Cut Paste (default) | `done` | Top-down Y-descending queue, 2-click overwrite confirm, `maxAxis = 500`, `maxSize = 100,000`. |
| `paste` | Copy Paste, Cut Paste | `done` | `above().offset(relative_paste)`, optional `paste_replace` (voids replaced drops). |

## 4. Settings, Mechanics & Server Validation

| Feature | Status | Notes |
| --- | --- | --- |
| `range` (`1..=15`) | `done` | Slider with `-`/`+` and `R` keybind; server-validated. |
| `fuzzy`, `connected_area`, `raytrace_fluid`, `place_on_top`, `paste_replace`, `affect_tiles`, `bind` | `done` | All 7 `ToggleableSettings`; `paste_replace` defaults `true` on Cut Paste. |
| `anchor` (`anchor_pos`, `anchor_side`, `anchor_list`) | `done` | `H` keybind and GUI button; cleared after build/exchange/destroy/cut-paste. |
| `rotate` (90 deg CW) | `blocked:GAP-BG2-04` | Position rotation (collision-free fresh `TagPos` vec) and standard vanilla properties (`facing`, `axis`, `north/east/south/west`, `rotation`, rail `shape`, `orientation`) are `done`. Arbitrary modded/custom `BlockState.rotate` needs `WorldRead.block_state_transform`. |
| `undo` (10-entry stack per gadget) | `done` | Building/CopyPaste (checks state still matches + `paid_survival` anti-dupe), Exchanging (re-swaps from inventory), Destruction (free single-use restore), unloaded-chunk & cross-dim checks. |
| `bind` to inventory (same-dim & cross-dim) | `done` | Vanilla containers (`storage_transfer_ex`, double chests, sided, rejects locked & unopened loot) and Marrow `PortBus` (`storagedrawers`, `tomsstorage`, etc.); checks loaded, world border, `player_may_interact`. |
| Nested player-inventory containers | `done` | Reads/extracts plain items from shulker boxes and bundles via `item_container_*` and `player_slot_container_extract`. |
| Fluid handling (1000 mB source) | `blocked:GAP-BG2-04` | `water_bucket`/`lava_bucket` <-> `bucket` + `PORT_DOMAIN_FLUID` + vanilla Nether evaporation `done`. Custom datapack dimensions using `EnvironmentAttributes.WATER_EVAPORATES` await `GAP-BG2-04`. |
| `BlockState.canSurvive` & `updateFromNeighbourShapes` | `blocked:GAP-BG2-04` | Pre-queue/preview/retry `canSurvive` (torches, cactus, crops, rails) and `RenderBlock` finalize `updateFromNeighbourShapes` (orphaned double-chest half, fences) await `GAP-BG2-04`. |
| Exact Silk Touch item cost & Exchanging loot return to bound inventory | `blocked:GAP-BG2-04` | Vanilla multi-count states (double slabs, candles, pickles, eggs, petals, leaf litter, snow layers) and `drop_block_loot(..., DROP_LOOT_TO_PLAYER_INV)` `done`. Exact loot-table Silk Touch cost query and routing arbitrary rolled drops directly to a bound inventory with snapshotted tool await `WorldWrite.roll_block_loot`. |
| `DENY_PROPERTIES` cleaning | `done` | Resets `age`, `waterlogged`, `lit`, `has_record`, `has_book`, `open`, `stage`, and `half=upper/lower` (keeps stair/trapdoor `top/bottom`). |
| `ServerTickHandler` pacing | `done` | `clamp(originalSize / 300, originalSize < 60 ? 1 : 5, 50)` blocks/tick. |
| `BG2Data` persistence | `done` | Checksummed `BG2W` v1 blob (`copy_map`, `te_map`, `undo_map`, `redprints`, `template_managers`, `render_blocks`). |
| `Template` JSON (BG2 + legacy BG1) & bomb protection | `done` | Full BG2 SNBT/JSON + legacy BG1 base64/gzip NBT with strict `2 MiB` / ratio / depth / node / `100,000`-block caps and server-side deny-list sanitization. |
| Energy (`marrow:energy` + `Config`) | `done` | Canonical `marrow:energy` `MCP1` component, `ItemDef.energy_cap`, `marrow:bar` HSV bar, exact FE checks/deductions; set `baseCost = 0` (or `Free (0 FE)` in Config screen) for standalone play without a generator mod. |

## 5. GUIs, Tooltips & Rendering

| Surface | Status | Notes |
| --- | --- | --- |
| Mode & Settings menu (`G`) | `done` | 100% clean-room (upstream `ModeRadialMenu.java` quarantined, Psi License). Beveled ring layout, MIT icons, tap-or-hold `G`, range slider, gadget-specific toggles, `beep.ogg`. |
| Destruction GUI (`G` or sneak-RMB) | `done` | 5 icon buttons, 5 cross-arranged `0..16` incremental sliders, live `W x H x D` readout, `Revert`, `Close`. |
| Copy/Cut Adjust Selection GUI | `done` | `Start`/`End` `X/Y/Z` incrementers, `Absolute`/`Relative` toggle, `Confirm`, `Close`, `Clear`. |
| Paste Adjust Placement GUI | `done` | 100% clean-room (upstream `PasteGUI.java` quarantined, GPL v2). `X/Y/Z` incrementers, `Confirm`, `Reset`, `Close`. |
| Material List GUI | `done` | Classic light-stone panel, recessed scrollable well, item icons, `have/need` green/red, all 6 sort modes, hover tooltip. |
| Template Manager GUI (Save/Load/Slots/Materials) | `done` | 100% clean-room (upstream `TemplateManagerGUI.java` quarantined, GPL v2). 2 filtered slots + 36 player slots, shift-click, carried cursor, name box, Save/Load, Render/Materials toggle. |
| Template Manager `Copy` / `Paste` clipboard | `blocked:GAP-BG2-02` | `Copy` works up to `16 KiB` (`CLIPBOARD_MAX_BYTES`); `> 16 KiB` templates fail closed. `Paste` cannot read the OS clipboard because no `Ui.get_clipboard` opcode exists. |
| Template Manager 3D preview (`GuiTemplatePreview`) | `blocked:GAP-BG2-03` | Interactive orbit/pan/zoom `BlockAppearance`-shaded voxel preview works now; real textured `BlockStateModel` `PictureInPictureRenderer` preview awaits `Ui.block_scene`. |
| In-world 3D ghost-block preview (`VBORenderer`) | `blocked:GAP-BG2-03` | Translucent `BlockAppearance` face-shaded neighbor-culled previews + red missing overlay + wireframes work now; real textured, biome-tinted `BlockStateModel`/`FluidModel` ghosts await `Gpu.world_block_draw` / `block_scene_*`. |
| `RenderBlock` 6 animations (`GROW`, `FADE`, `SQUISH`, `GROWUP`, `RISEUP`, `SNAP`) | `blocked:GAP-BG2-03` | `GROW`/`SQUISH` use `Gpu.world_item_draw`; `FADE`/`GROWUP`/`RISEUP`/`SNAP` use `Gpu.vfx_draw` + `PARTICLE_FLAG_BLOCK` bursts for `SNAP`. Real `BlockStateModel` + UV-adjusted `GROWUP`/`RISEUP` + `FluidModel` await `Gpu.world_block_draw`. |
| Destruction red overlay, Copy green box, Cut red box, Anchor green+white box, Bound blue box | `done` | `Gpu.vfx_draw` (`VFX_ALPHA`/`VFX_XRAY`) + `Gpu.line_draw` (`BEAM_PIXEL_WIDTH`, `BEAM_NO_DEPTH`). |
| Config screen (`OPEN_CONFIG`) | `done` | `has_config_screen: true`; edits all 11 upstream config keys + `Free (0 FE)` and `Defaults`. |
| Item tooltips (all 5 gadgets, Template, Redprint) | `done` | `Hold Shift`, `Bound to`, `Energy` (tidy vs comma-formatted), `Mode`, `Range`, `Block`, `voidwarning`, `Name`. |

## 6. Data, Recipes, Tags, Commands, Keybinds, Sounds, Config & Locales

| Surface | Count | Status | Notes |
| --- | --- | --- | --- |
| Shaped recipes | 6 / 6 | `done` | `gadget_{building,exchanging,copy_paste,cut_paste,destruction}`, `template_manager`. Uses `#c:*` tags (via Marrow `c_tags`). `0` collisions with vanilla `26.4.1` recipes. |
| Recipe advancements | 6 / 6 | `done` | Exact upstream `data/buildinggadgets2/advancement/recipes/misc/*.json`. |
| Block loot tables | 2 / 2 | `done` | `render_block` (empty), `template_manager` (drops self). |
| Tags | 3 / 3 | `done` | `buildinggadgets2:deny` (block), `c:relocation_not_supported` (block), `minecraft:enchantable/mining_loot` (item). |
| Commands | 1 root (3 subs) | `done` | `/buildinggadgets2 redprints list` (perm 0), `remove <name>` (perm 3), `give <name> <targets>` (perm 3). |
| Keybinds | 4 / 4 | `done` | `settings_menu` (`G`), `undo` (`U`), `anchor` (`H`), `range` (`R`) under `buildinggadgets2:main`. |
| Sounds | 1 / 1 | `done` | `buildinggadgets2:beep` (`beep.ogg`, `sounds.json`). |
| Config entries | 11 / 11 | `done` | `general.rayTraceRange` (`32`, `1..64`) + 5 gadgets' `maxPower` and `baseCost`. |
| Locales | 5 / 5 | `done` | `en_us`, `fr_fr`, `ja_jp`, `tr_tr`, `zh_cn` (0 em dashes). |
| Optional integrations (`AE2`, `Curios`, `Patchouli`) | 3 | `n/a` | External optional mods (Patchouli is also commented out in upstream `v26.1.2.4`). Marrow `PortBus` provides native interop with Marrow storage mods (`storagedrawers`, `tomsstorage`, etc.). |