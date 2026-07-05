# Helto Design System — Agent Instructions

You are applying the **Helto** design system to UI in a repo (ComfyUI custom
nodes, web panels, modals, or any dark-themed tool UI). This file is the
contract. Follow it exactly so every surface looks like it came from the same
designer. When in doubt, match the reference files, not your own taste.

The look in one line: **dark navy surfaces, a gold accent for
selection/active state, a blue ring for focus, gradient buttons, system fonts,
tight 5–6px radii.** It originates from the "Video Timeline Director" ComfyUI
node (`--htd-*` tokens); these docs generalize it for reuse.

---

## Files in this folder

| File | Use |
|------|-----|
| `reference/tokens.css` | Canonical design tokens. **Copy verbatim.** Single source of truth for every color/size. |
| `reference/components.css` | Copy-paste recipes for every primitive (buttons, inputs, menus, modals, pills, switch, slider, privacy). |
| `docs/tokens.md` | Token meanings, the role of each surface tier, and alias mapping to existing repos (`--htd-*`, comfyui-utils). |
| `docs/components.md` | Per-component rules, anatomy, and do/don't. |
| `docs/privacy.md` | **Mandatory** privacy / hide-mode rules. Read before touching any node that hides content. |
| `docs/adoption-checklist.md` | Step-by-step for introducing the system into a new repo. |
| `examples/demo.html` | Self-contained working demo (open in a browser). Mirror its structure. |

---

## The 10 rules (non-negotiable)

1. **Tokens only.** Never hardcode a color in a component. Reference a
   `--helto-*` variable. The *only* literal colors allowed in components are
   the documented gradient stops (gold `#4f4322→#3c3318`, danger
   `#5a2330→#471b25`) and semantic indicator dots — everything else is a token.

2. **Gold = selection/active. Blue = focus. Never swap them.**
   - Selected items, toggled-on buttons, checked switches, active menu rows,
     primary/affirmative buttons → **gold** (`--helto-accent` family).
   - Keyboard/focus rings on inputs and buttons → **blue**
     (`--helto-focus` + `--helto-focus-ring`). Blue is *only* ever a focus ring.

3. **Buttons are gradients, not flat fills.** Default
   `linear-gradient(180deg, --helto-surface-3, --helto-surface-2)`; hover steps
   one surface lighter; active/primary use the gold gradient; danger uses the
   red gradient. A primary action is NOT a solid blue or solid gold block — it
   is the gold gradient with `--helto-accent-strong` text.

4. **Respect the surface hierarchy** (deepest → raised):
   `--helto-bg` (inputs, grids, viewports) < `--helto-surface` (panels) <
   `--helto-surface-2` (fields, list items) < `--helto-surface-3` (button top) <
   `--helto-surface-hover`. Insets go *darker*, raised controls go *lighter*.

5. **Three text tiers only:** `--helto-text` (content),
   `--helto-text-dim` (secondary/values), `--helto-text-faint`
   (labels/placeholders/captions). Labels are uppercase, 11px, letter-spaced.

6. **System fonts.** `--helto-font-sans` for UI, `--helto-font-mono` for
   code/paths/values. Never add web-font `@import`s. Use
   `font-variant-numeric: tabular-nums` for numeric readouts (timecodes, counts).

7. **Radii & sizing.** Controls `--helto-radius-sm` (5px), panels/inputs
   `--helto-radius` (6px), modals `--helto-radius-lg` (10px). Controls are 24px
   tall (icon buttons 28px square); base font 12px.

8. **Elevation & motion.** Resting controls `--helto-shadow`; menus/modals
   `--helto-shadow-pop`; selected halo `--helto-shadow-glow`. Transitions are
   `0.12s ease`; pop-ins use `--helto-ease-spring`. Keep them subtle.

9. **Honor privacy.** If the UI hides content (hide-mode, privacy peek,
   masked prompts), you must preserve the hide/mask behavior and keep masked
   content visually unreadable. A masked text field's background MUST equal its
   normal background so transparent glyphs never show. See `docs/privacy.md`.
   This is a correctness requirement, not a style preference.

10. **Match, don't invent.** Reuse a recipe from `reference/components.css`
    before writing new CSS. If you need something not covered, compose it from
    tokens and the nearest existing pattern; do not introduce new colors,
    new radii, or a second accent hue.

---

## How to apply (quick path)

1. Add `reference/tokens.css` to the project so the `:root` variables exist
   wherever the UI renders. For an injected `<style>` (no shared stylesheet),
   inline the `:root` block at the top of that style string.
2. Build each control by copying the matching class from
   `reference/components.css`; rename classes to the repo's prefix if needed but
   keep the token references and structure.
3. For existing UI: replace its `:root`/palette with the tokens, then sweep
   every literal `#hex`, `hsl()`, and `rgba()` and re-point it to a token
   (focus rings → blue, selection/active → gold, destructive → danger).
4. Read `docs/privacy.md` and verify every hide/mask rule still works.
5. Validate against the checklist in `docs/adoption-checklist.md`.

## Self-styled widgets (no shared stylesheet)

Some nodes inject their own `<style>` string and don't load a shared CSS file.
They cannot use `var(--helto-*)` unless you inline the `:root` block first.
Two equally valid approaches:
- **Preferred:** prepend the `tokens.css` `:root` block to the injected style
  string, then use `var(--helto-*)` normally.
- **Acceptable:** use the literal token *values* (e.g. `#0d1320`, `#f1c75c`)
  directly. If you do, add a comment noting they are Helto tokens so they stay
  in sync. (This is how `comfyui-utils/web/load_video.js` and `video_comparer.js`
  are themed.)

## Definition of done

- No literal colors remain in components except documented gradient stops and
  indicator dots.
- Selection/active is gold; focus is a blue ring; the two are never confused.
- Buttons, inputs, menus, modals, pills, switches, and sliders match the
  recipes.
- All pre-existing privacy/hide behavior still hides content (verified, not
  assumed).
- It looks indistinguishable from `examples/demo.html`.
