---
name: obsidian-theme-workflow
description: >-
  Guides capturing automated Obsidian CDP screenshots and visual regression
  baselines across Reading View and Live Preview, compositing aligned showcase
  previews, and verifying releases for the Typora GitHub Obsidian theme.
---

# Obsidian Theme Screenshot, Regression & Release Workflow

## 1. Automated Obsidian CDP Screenshot Capture

1. **Install Updated Theme & Restart Obsidian with CDP**:
   - Copy updated `manifest.json` and `theme.css` into the test vault's `.obsidian/themes/Typora GitHub/` directory.
   - Restart Obsidian with remote debugging enabled so it reloads CSS from disk (do **not** call `app.customCss.readCssFolders()`, which is unavailable in Obsidian 1.15.x):
     ```zsh
     pkill -TERM -x Obsidian || true; sleep 2
     open -a Obsidian --args --remote-debugging-port=9222; sleep 4
     ```

2. **Connect & Prepare Workspace**:
   - Connect via Node `WebSocket` to `http://127.0.0.1:9222/json` (the page target whose URL includes `obsidian.md`).
   - Wait until `window.app?.workspace?.layoutReady === true`.
   - Save `leftSplit.collapsed`, `rightSplit.collapsed`, `showInlineTitle`, color scheme, and `app.customCss.theme` for restoration.
   - Collapse both sidebars, set `app.vault.setConfig("showInlineTitle", false)`, activate `"Typora GitHub"` via `await app.customCss.setTheme("Typora GitHub")`, and inject a temporary `<style>` element hiding `.workspace-tab-header:not(.is-active)` and `.status-bar`.

3. **Create & Focus Temporary Test Note**:
   - Create the synthetic test note inside Obsidian via `await app.vault.create(tempPath, content)` so it is indexed immediately.
   - Open it in a **dedicated active tab** instead of `getLeaf(false)` (which can silently open in a background tab and capture `"New tab"`):
     ```js
     const leaf = app.workspace.getLeaf("tab");
     await leaf.openFile(tmp, { active: true });
     app.workspace.setActiveLeaf(leaf, { focus: true });
     ```

4. **Capture Reading View & Live Preview**:
   - **Reading View**: `await leaf.setViewState({ ...leaf.getViewState(), state: { mode: "preview", source: false } })`.
   - **Live Preview**: `await leaf.setViewState({ ...leaf.getViewState(), state: { mode: "source", source: false } })`, then move the editor cursor to the end of the last line so top headings and blank lines are not `.cm-active`.
   - Set Retina viewport metrics with `Emulation.setDeviceMetricsOverride({ width: 960, height, deviceScaleFactor: 2, mobile: false })`.
   - **Full-Height Measurement**: Start with a tall viewport (e.g., `2600`) so CodeMirror 6 mounts every line, then measure the `getBoundingClientRect().bottom` of the last rendered block (`sizer` children in Reading View; last visible `.cm-line` / `.cm-embed-block` in Live Preview). Do **not** rely on `.cm-content` height alone, as CM6 includes ~1150px of scroll-past-end padding.
   - Toggle themes with `app.changeTheme("moonstone")` (Light) and `app.changeTheme("obsidian")` (Dark), scroll the active container to `0`, and capture with `Page.captureScreenshot({ format: "png" })`.

5. **Clean Up & Restore**:
   - Remove the injected `<style>`, detach the temporary tab (`leaf.detach()`), delete the temp note via `app.vault.delete(tmp)`, restore saved sidebar/config/theme settings, and clear `Emulation.clearDeviceMetricsOverride`.
   - Quit Obsidian and relaunch normally without `--remote-debugging-port`.

## 2. Compositing Showcase Split Preview (`screenshots/screenshot.png`)

- Capture `screenshots/light-preview.png` and `screenshots/dark-preview.png` from `examples/showcase.md` at `960x1160 @2x` (`1920x2320`).
- Crop both halves with an identical `cropRect` (`x: 0, y: 150, width: 1920, height: 2160`) and composite side-by-side into a `1920x1080` `screenshots/screenshot.png` so Light and Dark typography align horizontally pixel-for-pixel.

## 3. Pre-Release Verification

- Inspect all generated PNGs in `examples/baselines/` and `screenshots/` to confirm zero clipping, crisp text, and correct view modes.
- Confirm `manifest.json` `"version"` matches the exact SemVer git tag (without a `v` prefix), and verify `.github/workflows/release.yml` attaches both `manifest.json` and `theme.css` to the GitHub Release.
