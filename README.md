# Typora GitHub

An Obsidian community theme reproducing **Typora**'s **GitHub** layout in Light mode with a matching Night-inspired Dark palette, supporting Reading View, Live Preview, Source Mode, and workspace panels.

![Typora GitHub Split Preview](screenshots/screenshot.png)

<details>
<summary>Full Light & Dark Previews</summary>

### Light Mode
![Light Preview](screenshots/light-preview.png)

### Dark Mode
![Dark Preview](screenshots/dark-preview.png)

</details>

---

## Features

- **Unified Typora GitHub Layout**: Identical **Open Sans** typography, `1.6` line height, `H1`–`H6` heading scales (`H1`/`H2` bottom borders), block spacing, and responsive reading widths (`860px` → `1024px` → `1200px`) across both Light and Dark modes.
- **Light & Dark Color Palettes**: Classic Typora **GitHub** light colors paired with a **Night**-inspired dark palette for headings, links, tables, blockquotes, and horizontal rules.
- **Clean Lists & Code Blocks**: `30px` per-level list indentation without vertical indent guides, `disc → circle → square` bullets, and matching syntax highlighting in Reading View and Live Preview.

---

## Recommended Settings

- **Readable line length**: ON
- **Show inline title**: OFF (for Typora's exact top heading layout)

---

## Installation

### Obsidian Community Themes
1. View on [Obsidian Community Themes](https://community.obsidian.md/themes/typora-github), or open **Settings → Appearance → Themes → Manage** in Obsidian.
2. Search for **`Typora GitHub`** and click **Install and use**.

### Manual
1. Download `manifest.json` and `theme.css` from the [latest release](https://github.com/topos-lab/obsidian-theme-typora-github/releases/latest).
2. Copy them into `<YourVault>/.obsidian/themes/Typora GitHub/` and select **Typora GitHub** in **Settings → Appearance → Themes**.

---

## Known Differences vs. Typora

1. **Inline Title**: Obsidian displays the note filename above `# H1` by default; disable *Show inline title* in Settings to match Typora.
2. **Live Preview Active Line**: The focused line in CodeMirror 6 reveals raw Markdown tokens (`#`, `**`, `---`).
3. **Non-ASCII Bare URLs**: Obsidian auto-links bare URLs containing non-ASCII characters, whereas Typora in strict mode renders them as plain text.
4. **Syntax Tokenization & Engine**: PrismJS/CM6 tokenization and Chromium font rasterization differ slightly from Typora's CM5 and WebKit engine.
5. **Typora-Only Widgets**: Focus-mode gutter heading tags, floating table toolbar, and bottom-right code language input have no direct Obsidian equivalents.

---

## Credits & License

- Inspired by Typora's built-in **GitHub** and **Night** themes.
- Embeds **Open Sans** (Apache-2.0 / SIL OFL 1.1); see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Licensed under the [MIT License](LICENSE).
