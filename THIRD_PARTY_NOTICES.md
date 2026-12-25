# Third-Party Notices

This repository is an **unofficial, clean-room Marrow port** of **Building Gadgets 2**,
written from scratch in Blood for standalone vanilla Minecraft `26.4.1`. It is not made
by, endorsed by, or affiliated with Direwolf20, Direwolf20-MC, or the upstream Building
Gadgets 2 contributors.

## Upstream: Building Gadgets 2

- **Repository:** https://github.com/Direwolf20-MC/BuildingGadgets2
- **Author / Copyright:** Copyright (c) 2023 Direwolf20-MC (and upstream contributors)
- **Branch / Tag:** `main` / `v26.1.2.4`
- **Pinned commit SHA:** `31f3a1bdde70ad01cbd72ac4d76096c9c4af5b1e` (2026-12-02)
- **License:** MIT License, preserved verbatim in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)
- **Root `LICENSE` Git blob SHA-1:** `86774466b55cb9a8341682720c411757316eeedd`

## License Audit Summary

- Root `LICENSE`, `gradle.properties` (`mod_license=MIT`), and `src/main/resources/META-INF/neoforge.mods.toml` all declare the MIT License.
- Full recursive scan of all 447 tracked files found zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, `CREDITS*`, or `LICENSE.ASSETS` files, and zero bundled font files.
- `assets/buildinggadgets2/sounds/beep.ogg` (0.181 s stereo Vorbis, 44.1 kHz, 13,983 bytes) carries no third-party or non-permissive metadata tags and is distributed under the repository MIT License.
- Three upstream client GUI Java files carry file-level attribution headers referencing non-MIT licenses:
  - `src/main/java/com/direwolf20/buildinggadgets2/client/screen/ModeRadialMenu.java` (adapted from Vazkii's Psi, Psi License)
  - `src/main/java/com/direwolf20/buildinggadgets2/client/screen/PasteGUI.java` (parts adapted from TTerrag's Chisel, GNU GPL v2)
  - `src/main/java/com/direwolf20/buildinggadgets2/client/screen/TemplateManagerGUI.java` (parts adapted from TTerrag's Chisel, GNU GPL v2)
- **Strict clean-room quarantine:** Only the first 15 lines (license header and imports) of those three files were inspected during the license audit. Their implementation bodies were never read, copied, or translated. All Marrow screens (mode/settings menu, paste offset screen, and Template Manager screen) are written from scratch in Blood using Marrow's `kit_vanilla` and `marrow.Ui` APIs, specified solely from MIT-licensed functional contracts (`en_us.json`, `TemplateManagerContainer.java`, `TemplateManagerBE.java`, `Packet*.java`, `GadgetModes.java`, `GadgetNBT.java`, and upstream Patchouli documentation text).
- Zero other upstream Java files contain non-MIT license headers.

## Imported Upstream Resources (MIT)

- Active `blockstates/`, `items/`, `models/block/`, and `models/item/` JSON files for the 2 blocks and 8 items.
- Active block textures (`render_block.png`, `template_manager_{bottom,front,side,top}.png`) and item textures (`gadget_{building,copy_paste,cut_paste,destruction,exchanging}.png`, `template.png`, `redprint.png`), plus `icon.png` (copy of `gadget_building.png`).
- Active GUI icon textures (`slot_copy_paste_gadget.png`, `slot_template.png`, `textures/gui/mode/*.png`, `textures/gui/setting/*.png`).
- Sound definition and asset (`sounds.json`, `sounds/beep.ogg`).
- Localizations (`en_us.json`, `fr_fr.json`, `ja_jp.json`, `tr_tr.json`, `zh_cn.json`).
- Data files: 6 shaped recipes, 6 recipe advancements, 2 block loot tables, `data/buildinggadgets2/tags/block/deny.json`, `data/c/tags/block/relocation_not_supported.json`, and `data/minecraft/tags/item/enchantable/mining_loot.json`.

## Excluded Upstream Files

- All `src/main/java/**/*.java` source files (including the three quarantined GUI files listed above).
- `textures/gui/template_manager.png` and `textures/gui/material_list.png` (vanilla-style container background sheets; replaced with native Marrow `kit_vanilla` 9-slice bevels).
- `patchouli_books/**` and `textures/book/**` (optional external Patchouli guidebook, disabled in upstream `v26.1.2.4` `gradle.properties`).
- Unused legacy Building Gadgets 1 assets (`construction_*`, `cconstruction_*`, `blank_const_block`, `effect_block`, `orientable.json`, `gadget_cut_paste_old.png`).
- Gradle wrapper, build scripts, `.cache/`, and `META-INF/` NeoForge metadata.