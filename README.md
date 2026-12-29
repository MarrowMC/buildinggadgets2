# Building Gadgets 2 (Unofficial Marrow Port)

![Building Gadgets 2 on Marrow](docs/cover.webp)

An **unofficial, clean-room Marrow port** of [Building Gadgets 2](https://github.com/Direwolf20-MC/BuildingGadgets2) (`v26.1.2.4`, commit `31f3a1bdde70ad01cbd72ac4d76096c9c4af5b1e`, MIT) written from scratch in Blood for standalone, unmodified vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with Direwolf20 or the upstream Building Gadgets 2 contributors. Credit and thanks to Direwolf20 and all upstream contributors; see [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Status: `v0.0.1` (100% Functional Parity)

All **59 / 59** applicable upstream features are implemented and verified live on standalone vanilla Minecraft `26.4.1` (`1` `n/a` row for optional external mods AE2, Curios, and Patchouli; see [`PARITY.md`](PARITY.md)).

- **Requires:** Marrow `v0.3.9+` (post-`v0.3.8` `main` `0784086b+`, `SDK_SCHEMA_HASH` `0x1979CAB093B1DAB5`, including Pillar L PRs `#724` and `#769`).
- **Minecraft:** `26.4.1` (unmodified vanilla, standalone Marrow, no other mod loaders).
- **Verified:** `24/24` `marrow test`, `599/599` full gameplay + reload E2E (`1280x720`, `guiScale: 2`), `130/130` ultrawide E2E (`3440x1440`, `guiScale: 3`), `502/502` Pillar L parity E2E (`1280x720`), and `690/690` continuous demo capture (`274` live frames with `beep.ogg` audio).

## Included Content

- **5 Gadgets:** Building Gadget, Exchanging Gadget (accepts Silk Touch, rejects Fortune, routes rolled block loot to bound inventories), Copy Paste Gadget, Cut Paste Gadget (moves `BlockEntity` NBT with zero spill, reload-safe single-paste, refuses `onlyOpCanSetNbt` blocks like command blocks), and Destruction Gadget (voids with single-use undo). All 5 use canonical `marrow:energy`, HSV `marrow:bar`, and `MITX_FLAG_NO_REEQUIP_ANIM`.
- **2 Blocks:** Template Manager (2-slot container, `PortBus` `.PortIo` item capability, persistent `MCP1` slots, drops on break) and Render Block (transient animation block, `getShadeBrightness = 1.0`, no item, protects in-flight cut `BlockEntity` NBT on break).
- **2 Template Items:** Template (created from paper in the Template Manager; sneak-right-click for Material List) and Redprint (Creative/admin-only, preserves `BlockEntity` NBT, consumed on load into a Cut Paste Gadget).
- **11 Modes & 6 Animations:** Build to Me, Grid, Horizontal Row, Horizontal Wall, Stairs, Surface, Vertical Column, Vertical Wall, Copy, Cut, and Paste; textured `BlockStateModel` and `FluidModel` animations for `Grow`, `Fade`, `Squish`, `Grow Up` (UV-clipped), `Rise Up` (bottom-up UV-clipped), and `Snap` (with block particle bursts).
- **Textured 3D Previews:** Translucent, biome-tinted in-world ghost previews (up to `100,000` blocks via retained `Gpu.block_scene_*` for Copy/Cut Paste) and an interactive orbit/pan/zoom 3D `Ui.block_scene` preview inside the Template Manager.
- **Clipboard Import & Export (up to 2 MiB):** Template Manager `Copy` and `Paste` support BG2 JSON/SNBT and legacy BG1 base64/gzip NBT templates with decompression-bomb guards and server-side deny-list sanitization.
- **7 Screens (native Minecraft `kit_vanilla` pixel-art UI):** Mode & Settings menu, Destruction, Copy/Cut Adjust Selection, Paste Adjust Placement, Material List (6 sort modes), Template Manager, and Config (`OPEN_CONFIG`).
- **4 Keybinds:** `G` Settings Menu (tap-to-toggle or hold-to-close), `U` Undo, Anchor (unbound by default to avoid colliding with Accessories' default `H` keybind; toggle from the `G` menu or bind in **Options -> Controls -> Key Binds -> Building Gadgets 2**, or `key_key.buildinggadgets2.anchor` in `options.txt`), `R` Cycle Range (`1..15`).
- **Commands:** `/buildinggadgets2 redprints list` (all players), `remove <name>` (admin level 3), `give <name> <targets>` (admin level 3).
- **6 Shaped Recipes, 6 Advancements, 2 Loot Tables, 3 Tags, 1 Sound (`beep`), 5 Locales** (`en_us`, `fr_fr`, `ja_jp`, `tr_tr`, `zh_cn`).

## Energy & Standalone Play

Gadgets default to upstream FE capacities and per-block costs (`50` FE, `100` FE for Exchanging) stored in Marrow's canonical `marrow:energy` component. When playing standalone without an energy-charging mod, open the mod's Config screen (via Mod Menu) and click **Free (0 FE)**, or set `buildinggadgets2.power.<gadget>.baseCost = 0` in config.

## License & Clean-Room Note

MIT License ([`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)). Three upstream client GUI files (`ModeRadialMenu.java`, `PasteGUI.java`, `TemplateManagerGUI.java`) carry Psi License / GNU GPL v2 adaptation headers; their bodies were strictly quarantined (never read or copied) and all Marrow screens are written from scratch in Blood. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
