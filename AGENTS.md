# Typora GitHub Theme — Project Guidelines

## CSS Architecture
- **Unified Light/Dark Geometry**: Keep all typography, reading widths, heading scales, list indentation, table geometry, and block spacing in shared `body` CSS variables/rules. Restrict `.theme-light` and `.theme-dark` sections strictly to color palettes so Light and Dark modes align pixel-for-pixel.
- **`:has()` Selector Discipline**: Avoid unnecessary `:has()` selectors (flagged by Obsidian Community CSS lint). Use downward class overrides (e.g., `.cm-hmd-barelink` + `.cm-underline`) and forward adjacent sibling combinators (`+`) instead of `:not(:has(...))`. Keep only the intentional Live Preview CM6 blank-line rhythm rules (`:has(> br:only-child)`).
- **Offline Fonts**: Do not introduce external `@import` font URLs in `theme.css`.

## Visual Regression & Releases
- **Regression Verification**: After CSS changes, verify rendering against `examples/regression-test.md` in both Reading View and Live Preview (Light & Dark) and compare against `examples/baselines/{reading,live-preview}-{light,dark}.png`. Update baselines and `screenshots/` when visual changes are intentional.
- **Release Tagging**: Use exact SemVer tags matching `manifest.json` `"version"` without a `v` prefix (e.g., `1.0.1`). Pushing a SemVer tag triggers `.github/workflows/release.yml`, which validates the tag and attaches `manifest.json` and `theme.css` to the GitHub Release.
- For automated Obsidian CDP screenshot and baseline capture steps, use the `obsidian-theme-workflow` skill in `.agents/skills/obsidian-theme-workflow/SKILL.md`.
