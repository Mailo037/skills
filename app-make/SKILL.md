---
name: app-make
description: Use when creating a new app or building/changing an app's screens, or when the user says "app-make". Picks the right stack (e.g. "lightweight" = Tauri + Svelte) and keeps the app consistent - custom titlebar, own icon set, colours, spacing, alignment.
---

# app-make

How to make apps that feel like one polished product. Works for any AI agent. The user's own instructions in chat win over this file.

## 1. Pick the stack from the user's words
| User says | Use |
|---|---|
| "lightweight", "small", "fast", desktop | Tauri 2 + Svelte (Vite), Rust backend |
| desktop + mobile from one codebase | Tauri 2 + Svelte (desktop and mobile), shared Rust crates |
| "native", high performance desktop | Rust + a native GPU UI toolkit |
| web app / SaaS with accounts | SvelteKit or Next.js + Supabase |
| Android only, light | WebView shell + Svelte UI, Rust core over JNI if needed |
| "Electron" said explicitly | Electron, otherwise avoid it (too heavy) |
If unsure, pick the lighter option and say so in one line. Every app must run on Windows, macOS and Linux unless the user says otherwise.

## 2. Always a custom titlebar (desktop)
- Hide the system frame (Tauri: `decorations: false`) and draw your own titlebar: app logo, drag area, own min/max/close buttons.
- It must use the app's colours, font and icons, and handle drag, double-click maximize and window controls on all OSes.

## 3. One icon set, own icons
- Prefer your own icon set (SVG) over mixing libraries, so every icon has the same size, stroke width, corner rounding and visual weight.
- Same grid (e.g. 24x24), same stroke, all corners and tips rounded, centred in the box. Small parts (dots, arrow heads) solid.
- Toggle icons: outline when off, filled when on.
- Keep icon rules in a short `docs/ICONS.md` and check every new icon against the others side by side.
- App icon, favicon, tray and mobile icons all come from the same mark and match the in-app logo.

## 4. Design tokens first
Before building screens, set up one tokens file (CSS variables or theme module):
- Colours: background layers, text levels, one accent colour. No random new colours in components.
- Spacing scale (4 / 8 / 12 / 16 / 24 / 32), radius scale, font sizes, one font family.
- Every component uses only tokens. No magic numbers.

## 5. Consistency rules
- Spacing: same gaps for the same things everywhere. Alignment: things in a row share a baseline/centre line; check centring of icons in buttons.
- Build new screens from the app's existing components (copy the real values), not a "similar vibe".
- Flat UI: no random shadows, glows or coloured borders. Effects only as background accent.
- Buttons: rounded squares with radius by height; round only for avatars, dots, knobs, play buttons.
- No ALL-CAPS labels, no `[ bracket ]` labels.
- Dialogs and toasts: title + short text + needed buttons only.
- Never native browser UI (alert, default select, date picker); build custom ones in the app style.
- Settings: split into categories with a left nav, not one long page.
- Hide empty sections instead of showing empty blocks.
- Text must stay readable on every background (check contrast).

## 6. Check before you show
- Run the app, take screenshots of every new or changed screen and state, zoom in on icons, spacing and alignment, fix what looks off.
- End with a screenshot for the user (see the `dev-build` skill for commit, docs and test rules).
