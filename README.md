# Windows 11 Dark — Pear Desktop Theme

A clean, native-feeling **Windows 11 Dark Mode** theme (`#202020`) for [Pear Desktop](https://github.com/pear-devs/pear-desktop), paired with compact YouTube-style frosted glass playback controls.

![Preview](./themes/preview.png)

## Features

- **Native Windows 11 Dark Palette:** Replaces pure pitch-black surfaces with Windows 11 charcoal gray (`#202020` canvas, `#191919` titlebar/player bar, `#272727` elevated surfaces).
- **Unified Geometry:** Consistent `6px` / `8px` corner radii across search inputs, filter chips, sidebar buttons, context menus, and dialogs.
- **Frosted Glass Media Controls:** Compact translucent play/active overlays on cards (`32px`) and queue lists (`22px`).
- **Titlebar & Popup Integration:** Styles window control icons, right-click menus, and modal dialogs to match Windows 11.

## Installation

1. Download [`win11-dark.css`](./themes/win11-dark.css) and save it in a permanent folder on your computer.
2. Open **Pear Desktop**.
3. Go to **Options** → **Visual Tweaks** → **Themes** → **Import Custom CSS** *(press `Alt` if the top menu bar is hidden)*.
4. Select `win11-dark.css` and press `Ctrl + R` (or restart the app) to apply.

> **Note:** Disable the **Album Color Theme** plugin in **Plugins** if you want the `#202020` dark gray background to remain consistent across all tracks.

## Customization

You can adjust the accent color (defaults to Windows 11 Blue `#60cdff`) or surface shades by editing the CSS variables at the top of `win11-dark.css`:

```css
--win-bg-main: #202020;
--win-bg-titlebar: #191919;
--win-bg-surface: #272727;
--win-accent: #60cdff;
