# Components

Recipes live in [`../reference/components.css`](../reference/components.css).
This page covers the rules and gotchas per primitive. Copy the CSS, keep the
token references, rename classes to your repo's prefix if needed.

## Root & layout

- Put `.helto-root` on the outermost element: it sets the font, base color, and
  `box-sizing`. Everything inherits 12px / 1.4 system-ui.
- **Panels** (`.helto-panel`) hold content on `--helto-surface` with a subtle
  border and resting shadow. **Insets** (`.helto-inset`) are the dark wells
  (grids, viewports, canvases) on `--helto-bg`.
- Toolbars are a vertical gradient strip with an inset hairline
  (`box-shadow: inset 0 0 0 1px --helto-border`) and a 34px min-height. Separate
  groups with `.helto-toolbar-spacer`.

## Buttons

Anatomy: 24px tall (28px square for icon-only), 5px radius, gradient fill,
strong border, 6px internal gap for icon+label.

| Variant | When | Treatment |
|---|---|---|
| default | neutral actions | surface gradient, hover one step lighter |
| `.is-active` | toggled-on tool / view | gold gradient + `--helto-accent-strong` text + inset gold hairline |
| `.is-primary` | the affirmative action in a dialog | gold gradient (same as active) |
| `.is-danger` | destructive | red gradient, lighter red on hover |
| `.is-icon` | icon-only | 28px square, no padding |

### Semantic colour beyond dialogs

`.is-primary` and `.is-danger` are not dialog-only. Apply them wherever an
action carries that meaning so standalone buttons never read as dull/dead gray:

- **Constructive "+ add / insert" actions** (e.g. `+ Color`, `+ Add Row`) that
  sit alone in a panel or form take the **primary gold** gradient — they are
  affirmative actions.
- **Destructive actions** (`Delete`, `Remove`, `Clear` of saved data) always
  take `.is-danger`, in panels and rows, not just modal footers.
- **Toolbar utility buttons stay neutral.** A toolbar is a grouped strip of
  peers (Copy, Paste, `+ Obj`); colouring one gold/red there breaks the group.
  The semantic-colour rule is for buttons standing on their own surface, not for
  members of a toolbar cluster.
- Make sure *every* button gets the recipe — a button placed outside your styled
  containers will fall back to the browser's native gray control. Scope the base
  rule to the root (`.your-root button`), not just to toolbar/row selectors.

Do:
- Use `:focus-visible` → blue ring (shared rule covers buttons + inputs).
- Use inline SVGs at 1.8 stroke width, `fill: none`, round caps (`.helto-icon`).

Don't:
- ❌ Make a primary button a solid blue or solid gold block. It's a gradient.
- ❌ Use the blue focus color as a button background.
- ❌ Use flat (non-gradient) fills for raised buttons.
- ❌ Leave a button unstyled — a native gray control breaks the system.

## Text inputs, selects, textareas

- Fields/selects are 26px tall on `--helto-surface-2` with a strong border.
- Focus is the shared blue ring (`border-color: --helto-focus` + `--helto-focus-ring`).
- Numeric readouts use `.helto-number` + `tabular-nums`.
- Monospace content (prompts, code, paths) uses `--helto-font-mono`
  (`.helto-textarea.is-mono`).
- Placeholders use `--helto-text-faint`.

## Menus / dropdowns / context menus

- Floating surfaces on `--helto-surface` with `--helto-shadow-pop`, a strong
  border, and the `helto-pop` entrance animation.
- Items are 24px rows; hover → `--helto-surface-hover` + white text.
- The **active** item is marked with a **gold inset bar**
  (`box-shadow: inset 2px 0 0 --helto-accent`), not a blue highlight.

## Range slider

- 4px track on `--helto-border-strong`, 12px round gold thumb, `accent-color:
  --helto-accent` for native parts. Thumb hover scales up with a gold glow.

## Toggle switch

- 36×20 track; off = `--helto-surface-2`; **on = gold**
  (`--helto-accent-bg` track, `--helto-accent` knob). The knob slides 16px.

## Pills / status badges

- Rounded (999px) 24px chips. Neutral on `--helto-surface-2`. Status variants:
  `.is-ok` (green), `.is-warn` (amber), `.is-info` (blue), `.is-blocked` (red).
  Each has matching border/bg/text — use the recipe values, don't improvise.

## Modals / overlays

- Overlay: fixed, `rgba(6,9,15,0.72)` + `backdrop-filter: blur(4px)`, centered,
  fade-in.
- Card: `--helto-radius-lg`, the navy diagonal gradient
  `linear-gradient(135deg, rgba(27,35,51,0.92), rgba(13,19,32,0.96))`, strong
  border, `--helto-shadow-pop`, spring rise-in.
- Structure is always header / body / footer. Footer sits on `--helto-bg` with
  a top border and right-aligned buttons (primary gold + secondary neutral, or
  danger for destructive confirms).

## Cards / tiles & selection

- Tiles use a 2px transparent border that becomes `--helto-border-strong` on
  hover and **gold + glow** when `.is-selected`. Media backdrops are `#0a0e16`.
- This is the canonical selection treatment everywhere: **gold outline +
  `--helto-shadow-glow`**, never a blue border.

## Scrollbars

- Thin (8px) custom scrollbars via `.helto-scroll`: transparent track,
  translucent **focus-blue** pill thumb (`rgba(94,155,255,0.45)`, brightening
  to `0.7` on hover). Blue keeps the scrollbar as passive chrome — gold stays
  reserved for selection. Also sets `scrollbar-width`/`scrollbar-color` for
  Firefox.

## Privacy / hide-mode

See [`privacy.md`](privacy.md). The privacy helpers in `components.css`
(`.helto-hidden-collapsed`, `.helto-text-masked`, `.is-private`,
`.helto-privacy-status`) are part of the system and must be preserved when
restyling any node that conceals content.
