---
name: app-make
description: Use when creating a new app or building/changing an app's screens, or when the user says "app-make". Picks the right stack (e.g. "lightweight" = Tauri + Svelte) and keeps the app consistent and calm - custom titlebar, own rounded icon set, one corner radius, quiet colours, few outlines and dividers, right-click menus (long press on mobile), even padding that feels right, no filler text, and a written-down design language.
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
1. Should the app use mostly rounded shapes or mostly square/angular shapes? (This sets the one corner radius, rule 6.)
2. Should icons be partially filled or fully filled, and should the overall UI feel compact/small or spacious/large?

Use the answers to set the radius, icon treatment and scale tokens before building screens. If the user does not specify a preference, choose a consistent default and record it in `design.md`; do not ask the same preference again for every screen.

## 3. Keep the project guidance files
- Every app project must have `design.md` and `agents.md` in its project root. Create either file if it is missing; if it already exists, update it without discarding useful project-specific guidance.
- `design.md` records the app's visual direction and shared design system: colours, typography, spacing, components and interaction/motion rules.
- `agents.md` records project-specific instructions for AI agents, including the chosen stack, architecture conventions and checks to run.
- Keep both files consistent with the app as it evolves.

**Find the design language and write it down**
Before changing an app that already exists, find its design language first, then put it at the top of `design.md` so every agent keeps it.
- Look at: the tokens file (colours, sizes, radius, font, easing), the base components, and 2-3 screenshots of the main screens.
- Count which values the code really uses, e.g. `grep -rhoE "border-radius:[^;]+" src | sort | uniq -c | sort -rn` (same for colours, font sizes, gaps). The values used most are the real system; rare ones are usually mistakes to clean up, not new rules.
- Write a short "Design language" block, one line each. Every line is a rule you can check, not a mood word:
  - **Feel**: the app in one sentence.
  - **Surface**: how things stand out (fill, border or shadow).
  - **Shape**: the one radius, and what is fully round.
  - **Colour**: background, text levels, the one accent and where it is allowed.
  - **Type**: font, base size, weights.
  - **Motion**: duration, easing, what moves.
  - **Signature**: the one or two things that make it this app. Used sparingly.
  - **Never**: the things that would break the look.
- Under it: the tokens with their values, then every exception with its reason.
- If the code and `design.md` disagree, ask the user which one is right, then fix the other.

Example (a dark music app):
```
Feel: dark, calm and alive. Near black with one pink accent.
Surface: flat panels on a soft background glow. Things stand out by a solid fill, never a border or shadow.
Shape: one radius, 10 px. 6 px for tiny badges. Round only for avatars, knobs, dots and play buttons.
Colour: one text colour at 4 strengths (100 / 72 / 56 / 22 %). Pink only for the current state and the main action.
Type: one font, small (13.5 px body), no ALL-CAPS.
Motion: 150-350 ms ease-out. Buttons spring a little on press, icons morph between states.
Signature: ASCII characters as an accent only (background raster, loading shimmer).
Never: outlines, glow on panels, [ bracket ] labels, pill buttons.
```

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
- Colours: background layers, text levels, one accent colour. No random new colours in components. Easy text levels: one text colour at a few strengths (e.g. 100 / 72 / 56 / 22 % opacity) instead of many greys.
- Spacing scale (4 / 8 / 12 / 16 / 24 / 32), one corner radius (below), font sizes, one font family, one easing curve.
- Font: pick one that fits the app's vibe, not always Inter. Examples: Figtree or Plus Jakarta Sans (friendly, soft), Manrope or Outfit (clean, modern), DM Sans (calm, simple), Geist or IBM Plex Sans (technical, tools), Space Grotesk (bold, a bit playful). If you are not sure what fits, just use Inter. Write the choice and why in `design.md`, and ship the font with the app (no loading from the web at runtime).
- Every component uses only tokens. No magic numbers.

**One corner radius for (almost) everything**
- Pick one radius and use it everywhere: cards, panels, buttons, inputs, menus, dialogs, tiles, covers, chips, tooltips. Keep it in one token (`--radius`, e.g. 10 px). This is the biggest single thing that makes an app look like one product.
- Only these exceptions:
  - Tiny things (badges, checkboxes, keycaps, about 24 px and smaller): one small token, `--radius-sm` (e.g. 6 px).
  - A box inside a rounded box with padding: outer radius minus the padding (never below `--radius-sm`), so both corners run parallel.
  - Really round things: avatars, dots, switch knobs, spinners, play buttons (`50%`).
  - Parts touching a screen or window edge (bottom sheets, side panels): round only the free corners, with the same token.
- The radius follows the icons. Icons and UI must look like they come from the same hand:
  - Very round, soft icons (big corner rounding, thick round strokes) → large radius (e.g. 12-16 px), soft and friendly.
  - Slightly rounded icons (small corner rounding, thin strokes) → medium radius (e.g. 8-10 px).
  - Sharp or square icons → small radius (e.g. 2-4 px) or none.
  - Pick the icon set first, then set the radius to match it, not the other way round. If the icons change, check the radius again.
  - Check: put an icon button next to a card and a button at large zoom. The corners of the icon and the corners of the boxes should feel the same.
- Not too many radii: the whole app has only 2 radius tokens (`--radius` and `--radius-sm`), plus `50%` for round things. Never add a third "medium" or "large" one just for one place.
- No other values. Not 7, 9, 12 or 14 "because it looked nicer here". Many almost-equal radii make an app look messy, even if nobody can say why.
- Never write a radius as a number in a component. Always use the token, so a new value cannot sneak in.
- Check: search the code for `border-radius` (or the toolkit's corner setting) and count the different values. More than 3 (the two tokens and `50%`) means it needs a clean-up.

## 7. Modular: fixed components first
- Before building screens, make a small set of fixed base components (templates): button, icon button, toggle, input, menu, context menu, list row, card, dialog, toast, scroll frame, empty state.
- Every screen is built only from these. No one-off copies with slightly different padding, radius or colours, so there is no pile of near-identical components.
- Need a variant? Add a prop to the base component (size, kind), don't make a new component.
- Change the look in one place (the base component or tokens) and it changes everywhere.

## 8. Never pop, always fade
- Nothing just appears or disappears (visible true/false, `{#if}` without a transition, `display: none` switches). Everything that shows, hides or swaps fades, slides or cross-fades.
- Sidebars and panels slide + fade out, toggled backgrounds fade, new content cross-fades in. Short and calm: about 150-300 ms, ease-out.
- Respect "reduce motion": then just a quick fade, no movement.
- In Svelte 5 transitions are local: when an outer `{#if}` toggles, use `|global` so the fade still plays.

**Sidebars: always collapsible, always animated**
- Every sidebar (navigation, library, details, queue) can be collapsed and opened again: a button in or next to it, plus a keyboard shortcut on desktop. Remember the state between starts.
- Collapsed means a slim icon rail (icons only, same size and place as when open), or fully hidden when the content still makes sense without it.
- The animation must be smooth: the width slides (about 200-250 ms, ease-out), labels fade out before the width shrinks and fade in after it grows, so text never squeezes, wraps or gets cut mid-letter. Animate with `transform` or one width change, not by re-laying out every row.
- Icons stay on the same spot and line while it opens or closes. They must not jump, move sideways or change size.
- The main content follows smoothly at the same speed. It never jumps to its new width after the sidebar is done.
- When collapsed: every icon gets a tooltip with its label, the active item still shows its lighter fill, and nothing important (counts, the current page) is lost.
- On small screens (phone width) the sidebar becomes a drawer that slides in over the content, with the page dimmed behind it; tap outside or swipe to close.
- Check it in screenshots open, closed and halfway through the animation (slow it down if needed).

## 9. Scroll frames fade at the edges
- Every scrolling area (lists, lyrics, menus, side panels, sheets) gets a soft gradient fade at the top and bottom edge where content is cut off, instead of a hard cut.
- Use a mask (`mask-image: linear-gradient(transparent, #000 32px, #000 calc(100% - 32px), transparent)`) or the app's shared helper (e.g. a `fadeEdges` action), and only show the fade on the side where there is more to scroll.
- Put it in the base scroll-frame component (rule 7) so every list gets it.
- Style the scrollbar too: never leave the default system scrollbar (a white or grey block/track on the side). Use a thin bar in the app's colours with a transparent track, or hide it where it is not needed (e.g. overlay bar that fades in on hover/scroll). Set it once globally and in the scroll-frame component (`scrollbar-width: thin; scrollbar-color: <thumb> transparent;` plus `::-webkit-scrollbar` rules).
- Check every scrolling area (also dialogs, menus, dropdowns, text areas, code blocks) in dark and light theme for leftover white scrollbars, tracks or corners (`::-webkit-scrollbar-corner`).

## 10. Consistency rules
- Spacing: same gaps for the same things everywhere. Alignment: things in a row share a baseline/centre line; check centring of icons in buttons.
- Build new screens from the app's existing components (copy the real values), not a "similar vibe".
- Flat UI: no random shadows, glows or coloured borders. Effects only as background accent (see rule 11).
- Buttons: rounded squares with the shared radius (rule 6), not pills; round only for avatars, dots, knobs, play buttons. An icon never sits in a circle, icon backgrounds are rounded squares too.
- Even edge insets: a button, clear `x` or badge at the edge of an input or bar is as far from the side as from the top and bottom.
- No ALL-CAPS labels, no `[ bracket ]` labels.
- Dialogs and toasts: title + short text + needed buttons only.
- Never native browser UI (alert, default select, date picker); build custom ones in the app style.
- Settings: split into categories with a left nav, not one long page.
- Hide empty sections instead of showing empty blocks.
- Text must stay readable on every background (check contrast).

**Right-click menus (and long press on mobile)**
- Every thing the user can act on (list rows, cards, tiles, tabs, sidebar items, files, messages) gets a right-click menu with its actions (open, rename, copy, share, delete, ...). Users expect it; do not hide actions only behind a small `...` button.
- Desktop right-click and mobile long press are the same gesture: both open the same menu with the same actions in the same order. Build one context-menu component and hook it to both (`contextmenu` event plus a long-press of about 450-500 ms on touch).
- On mobile the menu opens as a bottom sheet (or a menu next to the finger), with a small haptic tap if the platform has it. Long press must not also select text or start the system menu (`user-select: none`, `-webkit-touch-callout: none` on those items).
- On desktop the same is true the other way round: anything that has a long-press menu on mobile has a right-click menu on desktop. No action exists only on one platform.
- The menu uses the app's look (rule 6 radius, own icons, fade in, rule 8), never the browser's default menu. Turn off the native menu on app surfaces; keep it only in text fields if copy/paste needs it.
- Dangerous actions (delete, remove) sit at the bottom, apart from the rest, and ask before they act.
- If there is a `...` button too, it opens the exact same menu.

**Padding and feel**
- Padding decides how the app feels. Too little feels cramped and cheap, too much feels empty and slow. Pick it from the spacing scale (rule 6) and keep it the same for the same kind of thing everywhere.
- Inside a box, the padding is even on all sides, or clearly bigger on the left/right than top/bottom, never random. Text never touches or almost touches an edge.
- Things that belong together are closer to each other than to the next group (e.g. title and its text 4-8 px, between cards 12-16 px, between sections 24-32 px).
- Click/tap targets are big enough: at least about 32 px on desktop and 44 px on touch, even when the icon inside is small (grow the padding, not the icon).
- Rows in a list all have the same height and inner padding; icons, text and buttons line up in the same columns from row to row.
- Compact or spacious (rule 2) changes the scale for the whole app, not single screens.
- Check the feel, not only the numbers: look at a screen at 100 % zoom and ask "does it breathe, is anything squeezed, is anything floating alone?". Fix the padding until it feels calm and even.

## 11. Calm and quiet, no clutter
The app should feel calm. When in doubt, take something away instead of adding it.

**Few outlines**
- Do not put a border around every card, button, input and tile. Separate things with a slightly lighter background or with space.
- Selected or active items (tabs, nav rows, chips, tiles): a lighter fill only, never an outline or ring.
- Use a border only where it is really needed (e.g. an input on a surface of the same colour), then thin and low contrast.

**Calm colours, no gradients**
- Neutral, muted colours: a dark or light neutral background, soft greys for layers and text, one accent colour used only for the main action and the current state.
- No neon, no large saturated areas, no rainbow of status colours.
- No gradients (backgrounds, buttons, text, borders, icons) unless the user asks for them. Only exception: the functional scroll-edge fade (rule 9).

**Rounded icons**
- Icons have rounded corners and rounded line ends (`stroke-linecap="round"`, `stroke-linejoin="round"`). No sharp, pointy icons.
- Icon tiles and icon buttons are rounded too.

**Few dividers**
- Do not draw a line between every row, section and panel. Group with spacing and background instead.
- At most one divider where two big areas meet, and only if space alone does not make it clear.

**No dead text**
Every piece of text must help the user do or understand something. Remove filler like this:
- The maker or company name in the titlebar or sidebar (e.g. "Kraden Labs").
- A tagline under the app name (e.g. "Storage utility").
- Small uppercase eyebrow labels or breadcrumbs above the page title (e.g. "Your system / Overview") when the sidebar already shows where you are.
- Section numbers like "01", "02" and labels that repeat the card title.
- Subtitles that only say the title again in more words (e.g. "Inspect your files and see what is using memory" under "Storage at a glance").
- Version numbers, "beta" pills or decorative text that nobody asked for.

Test: cover the text with your finger. If the user would not miss it, delete it. The page title alone is usually enough.

## 12. Release workflow by default
- Unless the user explicitly opts out, include a CI release workflow in every app project.
- On pushes to the default branch, build distributable artifacts for all supported targets, sign them, and publish a versioned release. Follow the project's existing versioning convention and ensure each release has a unique version/tag.
- Store signing credentials only in the CI provider's secret store; never commit them. If required credentials are missing, fail clearly instead of publishing unsigned artifacts.

## 13. Check before you show
- Run the app, take screenshots of every new or changed screen and state, zoom in on icons, spacing and alignment, fix what looks off.
- Then go through rule 11 once more: count outlines, dividers, gradients and bits of text on the screen and remove what is not needed.
- Check padding and feel (rule 10): even insets, nothing cramped, nothing lost in empty space, same row heights.
- Right-click every item that can be acted on, and long press it at phone width: both must open the same menu.
- End with a screenshot for the user (see the `dev-build` skill for commit, docs and test rules).
