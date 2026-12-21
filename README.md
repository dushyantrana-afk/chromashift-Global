# ChromaShift

A Manifest V3 browser extension (Chrome / Edge / Brave) that dynamically re-themes any webpage — Light, Dark, Preset, or fully Custom — with per-domain memory, zero flash-of-unstyled-content, and a WCAG-aware "Smart Rendering Engine" that recolors pages without touching images, video, or canvas content.

## Features

- **Four modes:** Off, Light, Dark, and Custom (your own background/surface/text/accent colors plus brightness, contrast, and warmth sliders).
- **Built-in presets:** Catppuccin Mocha, Dracula, Nord, Solarized Sepia, Cyberpunk Midnight, and more — or save your own as a user preset.
- **Per-domain memory:** pin a mode/preset to a specific site; ChromaShift remembers it on your next visit.
- **Zero FOUC:** a synchronous gate hides the page at `document_start` and reveals it only after the saved theme is ready, so you never see an unstyled flash.
- **Smart Rendering Engine:**
  - Computes real WCAG contrast ratios and nudges only the colors that actually need it, preserving each site's original hue and brand colors where possible.
  - Never applies filters or forced colors to `<img>`, `<video>`, `<canvas>`, `<svg>`, or `<picture>` elements, and now also recognizes containers that merely *wrap* media (even nested a few levels deep) so product photos, lazy-loaded images, and image placeholders are never painted over.
  - Fixes low-contrast icons, dimmed/"ghost" buttons, and code-editor text cursors (Monaco, CodeMirror, Ace) that are otherwise invisible in dark themes.
- **SPA-aware:** a `MutationObserver` re-applies theming as single-page apps swap content in and out, without a full page reload.
- **Lightweight by design:** full-page classification runs once per page load (chunked via `requestIdleCallback`); live slider/preset changes only recompute colors for already-tracked elements, so previews stay smooth.

## Installation (unpacked / developer mode)

1. Download or clone this repository.
2. Open `chrome://extensions` (or `edge://extensions`, or `brave://extensions`) in your browser.
3. Enable **Developer mode** (toggle, usually top-right).
4. Click **Load unpacked** and select the project folder (the one containing `manifest.json`).
5. Pin the ChromaShift icon to your toolbar for quick access.

## Usage

1. Click the ChromaShift toolbar icon to open the popup.
2. Pick a mode: **Off**, **Light**, **Dark**, or **Custom**.
3. For Custom, pick a preset swatch or open the **Custom Palette Studio** to set your own colors and adjust brightness/contrast/warmth.
4. Check **Pin to this site** in the popup footer to lock the current mode/preset to the active domain; leave it unchecked to use your global default everywhere else.
5. Reload any tabs that were already open before you installed the extension (a known Manifest V3 limitation — see below).

## Project structure

```
.
├── manifest.json       # MV3 manifest, permissions, content script registration
├── background.js       # Service worker: default settings, restricted-URL checks, per-tab badge
├── content.js          # Injected at document_start: theming engine, color math, DOM classification
├── popup.html           # Popup UI markup
├── popup.css           # Popup styling (glassmorphic UI)
├── popup.js            # Popup logic: mode/preset switching, live preview, presets CRUD
└── icons/              # Toolbar/extension icons (16/32/48/128px)
```

## Permissions explained

| Permission | Why it's needed |
|---|---|
| `storage` | Save your settings and per-site preferences locally. |
| `scripting` | Inject/re-inject the content script into tabs that were open before install (MV3 limitation). |
| `tabs` / `activeTab` | Detect the active tab's domain and show per-tab status in the toolbar badge. |
| `host_permissions: <all_urls>` | Theme any site you visit. ChromaShift does not send data anywhere — all theming happens locally in the page. |

## Known limitations

- **Already-open tabs:** tabs opened before the extension was installed or updated won't have the content script until you refresh them (standard MV3 behavior; the popup falls back to `chrome.scripting.executeScript` where possible).
- **Deeply nested media:** the engine skips theming containers that wrap an image/video up to 4 DOM levels deep. In rare cases of deeper nesting, a container may still be recolored instead of left transparent.
- **Restricted pages:** browser internal pages (`chrome://`, extension settings, web stores, etc.) can't be themed — this is a browser-enforced restriction, not a bug.

## Contributing / local development

No build step is required — this is plain HTML/CSS/JS loaded directly by the browser. After making changes, go to `chrome://extensions` and click the reload icon on the ChromaShift card to pick them up.

## License

Add your preferred license here (e.g. MIT) before publishing.
