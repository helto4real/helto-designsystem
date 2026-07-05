# Adoption Checklist

Use this when introducing the Helto design system into a new repo, or
converting an existing UI to it.

## 1. Install tokens
- [ ] Copy `reference/tokens.css` into the project (or inline its `:root` block
      into each injected `<style>` string for self-styled widgets).
- [ ] Confirm the `:root` variables are in scope wherever the UI mounts
      (a shared stylesheet loaded by the node, or inlined per widget).

## 2. Build / convert components
- [ ] For new UI: copy each control from `reference/components.css`.
- [ ] For existing UI: replace the old palette/`:root` with the tokens, then
      sweep the codebase for literal colors and re-point each to a token:
  - [ ] `grep -nE "#[0-9a-fA-F]{3,6}|hsl\(|hsla\(|rgba?\("` over CSS + JS.
  - [ ] Focus rings / input focus → `--helto-focus` + `--helto-focus-ring` (blue).
  - [ ] Selected / active / checked / primary → `--helto-accent*` (gold).
  - [ ] Destructive → `--helto-danger*`.
  - [ ] Surfaces by depth (insets darker, raised lighter).
  - [ ] Fonts → `--helto-font-sans` / `--helto-font-mono`; remove web-font imports.
- [ ] Leave only documented literals: gradient stops, media-tile backdrops
      (`#0a0e16` / `#070a11`), and semantic indicator dots.

## 3. Self-styled widgets
- [ ] For nodes that inject their own `<style>` and can't see the shared
      `:root`: either prepend the tokens `:root` block to the style string, or
      use the literal token values with a "Helto tokens" comment.

## 4. Privacy (do not skip)
- [ ] Read `docs/privacy.md`.
- [ ] Verify every hide/mask rule still conceals content.
- [ ] Masked-field background == normal field background (same token).
- [ ] JS covers/placeholders stay opaque and still toggle.

## 5. Validate
- [ ] No literal colors remain except the documented exceptions.
- [ ] Gold = selection/active, blue = focus, never confused.
- [ ] Buttons/inputs/menus/modals/pills/switch/slider match the recipes.
- [ ] Side-by-side with `examples/demo.html`, the UI is indistinguishable.
- [ ] Run the project's UI/CSS tests if any; confirm balanced braces and a
      clean console.

## Anti-patterns to reject
- A second accent hue, a blue selection, or a gold focus ring.
- Flat (non-gradient) raised buttons; solid-fill primary buttons.
- Hardcoded hex in components instead of tokens.
- Web-font `@import`s.
- Weakening or deleting a privacy `!important` rule, or a translucent/light
  privacy cover.
