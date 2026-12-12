# FluentEmoji-MC

[简体中文](README.zh-CN.md)

High-resolution (96×96 per glyph) **Microsoft Fluent Emoji (3D)** bitmap font resource pack for Minecraft, packed cleanly into compact 1536×1536 atlas sheets (`height: 12`, `ascent: 10`).

## Two Editions

Both editions are published in [Releases](https://github.com/Speechlessmanbilibili/FluentEmoji-MC/releases):

| Edition | File | Coverage | Recommended For |
| --- | --- | --- | --- |
| **Standard Edition** (repo root) | `FluentEmoji-MC-3D-96x.zip` | **1,261** emojis (5 sheets); excludes 110 BMP (`U+0000`–`U+FFFF`) default text-presentation symbols (`Emoji_Presentation=No` per Unicode UTS #51, such as `©`, `®`, `™`, arrows, play triangles, and small squares) | **Recommended default** — prevents UI symbols and punctuation in Minecraft and mods from turning into 3D colored icons |
| **Full Edition** (optional, `variants/full`) | `FluentEmoji-MC-3D-96x-Full.zip` | **1,371** single-codepoint emojis (6 sheets, including the 110 BMP text-presentation symbols) | Players who want full single-codepoint parity with every Fluent Emoji asset |

## Why 96×96?

- Minecraft's `FontTexture` dynamic atlas pages are fixed at 256×256 with 1 px glyph spacing, so 256×256 raw glyphs cannot fit inside a page, and 128×128 wastes 75% of each page (only 1 glyph per page).
- 96×96 packs **4 emojis per 256×256 atlas page** with full vanilla compatibility, and provides exact **2× supersampling** at `guiScale = 4` (where `height: 12` renders at 48×48 screen pixels) — hitting the bilinear sampling sweet spot with zero shimmering when paired with [CrispType](https://github.com/Speechlessmanbilibili/CrispType).

## Installation & Stacking Order

1. Place `FluentEmoji-MC-3D-96x.zip` (or the optional `FluentEmoji-MC-3D-96x-Full.zip`) into `.minecraft/resourcepacks/`.
2. Recommended stacking order (top to bottom):
   - **FluentEmoji-MC** (`FluentEmoji-MC-3D-96x.zip`)
   - [SourceHanSansSC-MC](https://github.com/Speechlessmanbilibili/SourceHanSansSC-MC) (optional vector font pack)
   - UI resource packs such as CozyUI+
3. Works standalone in vanilla Minecraft; install [CrispType](https://github.com/Speechlessmanbilibili/CrispType) in `mods/` for smooth `FilterMode.LINEAR` emoji rendering at any `guiScale`.

## License & Attribution

- All 3D emoji artwork is sourced from Microsoft's official [fluentui-emoji](https://github.com/microsoft/fluentui-emoji) repository under the **MIT License** (`Copyright (c) Microsoft Corporation`). Full license text is preserved verbatim in [LICENSE](LICENSE).
- Packaging metadata, atlas layout, and documentation in this repository are likewise released under the **MIT License**.
