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

## 2. Ask two visual preference questions
When the user's visual preferences are not already clear, ask these two questions before choosing the final visual direction:
1. Should the app use mostly rounded shapes or mostly square/angular shapes?
2. Should icons be partially filled or fully filled, and should the overall UI feel compact/small or spacious/large?

Use the answers to set the radius, icon treatment and scale tokens before building screens. If the user does not specify a preference, choose a consistent default and record it in `design.md`; do not ask the same preference again for every screen.

## 3. Keep the project guidance files
- Every app project must have `design.md` and `agents.md` in its project root. Create either file if it is missing; if it already exists, update it without discarding useful project-specific guidance.
- `design.md` records the app's visual direction and shared design system: colours, typography, spacing, components and interaction/motion rules.
- `agents.md` records project-specific instructions for AI agents, including the chosen stack, architecture conventions and checks to run.
- Keep both files consistent with the app as it evolves.

## 4. Always a custom titlebar (desktop)
- Hide the system frame (Tauri: `decorations: false`) and draw your own titlebar: app logo, drag area, own min/max/close buttons.
- It must use the app's colours, font and icons, and handle drag, double-click maximize and window controls on all OSes.

## 5. One icon set, own icons
- Prefer your own icon set (SVG) over mixing libraries, so every icon has the same size, stroke width, corner rounding and visual weight.
- Same grid (e.g. 24x24), same stroke, all corners and tips rounded, centred in the box. Small parts (dots, arrow heads) solid.
- Toggle icons: outline when off, filled when on.
- Keep icon rules in a short `docs/ICONS.md` and check every new icon against the others side by side.
- App icon, favicon, tray and mobile icons all come from the same mark and match the in-app logo.

## 6. Design tokens first
Before building screens, set up one tokens file (CSS variables or theme module):
- Colours: background layers, text levels, one accent colour. No random new colours in components.
- Spacing scale (4 / 8 / 12 / 16 / 24 / 32), radius scale, font sizes, one font family.
- Every component uses only tokens. No magic numbers.

## 7. Modular: fixed components first
- Before building screens, make a small set of fixed base components (templates): button, icon button, toggle, input, menu, list row, card, dialog, toast, scroll frame, empty state.
- Every screen is built only from these. No one-off copies with slightly different padding, radius or colours, so there is no pile of near-identical components.
- Need a variant? Add a prop to the base component (size, kind), don't make a new component.
- Change the look in one place (the base component or tokens) and it changes everywhere.

## 8. Never pop, always fade
- Nothing just appears or disappears (visible true/false, `{#if}` without a transition, `display: none` switches). Everything that shows, hides or swaps fades, slides or cross-fades.
- Sidebars and panels slide + fade out, toggled backgrounds fade, new content cross-fades in. Short and calm: about 150-300 ms, ease-out.
- Respect "reduce motion": then just a quick fade, no movement.
- In Svelte 5 transitions are local: when an outer `{#if}` toggles, use `|global` so the fade still plays.

## 9. Scroll frames fade at the edges
- Every scrolling area (lists, lyrics, menus, side panels, sheets) gets a soft gradient fade at the top and bottom edge where content is cut off, instead of a hard cut.
- Use a mask (`mask-image: linear-gradient(transparent, #000 32px, #000 calc(100% - 32px), transparent)`) or the app's shared helper (e.g. a `fadeEdges` action), and only show the fade on the side where there is more to scroll.
- Put it in the base scroll-frame component (rule 5) so every list gets it.
- Style the scrollbar too: never leave the default system scrollbar (a white or grey block/track on the side). Use a thin bar in the app's colours with a transparent track, or hide it where it is not needed (e.g. overlay bar that fades in on hover/scroll). Set it once globally and in the scroll-frame component (`scrollbar-width: thin; scrollbar-color: <thumb> transparent;` plus `::-webkit-scrollbar` rules).
- Check every scrolling area (also dialogs, menus, dropdowns, text areas, code blocks) in dark and light theme for leftover white scrollbars, tracks or corners (`::-webkit-scrollbar-corner`).

## 10. Consistency rules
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

## 11. Release workflow by default
- Unless the user explicitly opts out, include a CI release workflow in every app project.
- On pushes to the default branch, build distributable artifacts for all supported targets, sign them, and publish a versioned release. Follow the project's existing versioning convention and ensure each release has a unique version/tag.
- Store signing credentials only in the CI provider's secret store; never commit them. If required credentials are missing, fail clearly instead of publishing unsigned artifacts.

## 12. Check before you show
- Run the app, take screenshots of every new or changed screen and state, zoom in on icons, spacing and alignment, fix what looks off.
- End with a screenshot for the user (see the `dev-build` skill for commit, docs and test rules).
