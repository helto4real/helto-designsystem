# Privacy / Hide-Mode (mandatory)

Many Helto nodes can **conceal their content** — hide preview thumbnails, mask
prompt text, blur a grid — so sensitive output isn't visible on screen or in
screenshots/recordings. This is a **functional feature**, not decoration. When
you restyle a node, the hide/mask behavior must keep working and masked content
must remain visually unreadable.

> Scope: this page is about the **visual** hide-mode (CSS/DOM). It is distinct
> from any **data** encryption layer (e.g. AES envelopes stored in widgets) — do
> not touch that when restyling; it is out of scope for the design system.

## The five patterns

All are in [`../reference/components.css`](../reference/components.css) under the
PRIVACY section. Reuse them; do not weaken them.

### 1. Collapse + blur a region
For thumbnail grids / preview areas. While hidden:
```css
.helto-hidden-collapsed {
  opacity: 0 !important;
  filter: blur(8px) !important;
  pointer-events: none !important;
}
```
Toggle the class from JS when entering/leaving hide-mode.

### 2. Mask text in an input/textarea  ← most error-prone
Transparent glyphs alone are not enough — the **background must equal the
field's normal background** so partially-rendered text or selection never
shows. Reveal on hover.
```css
.helto-text-masked {
  background: var(--helto-bg) !important;     /* == the field's own bg */
  border-color: var(--helto-bg) !important;
  color: transparent !important;
  -webkit-text-fill-color: transparent !important;
  caret-color: transparent !important;
  text-shadow: none !important;
}
.helto-text-masked::placeholder { color: transparent !important; }
```
**Critical:** if you change the field background token, change the mask
background to the *same* token in the same commit. A mismatch makes hidden text
faintly visible. (This exact bug is why the mask background is a token, not a
hardcoded hex.)

### 3. Peek-to-reveal container
Hide media/text until the user hovers the panel. Put `.is-private` on the root:
```css
.helto-root.is-private .helto-private img,
.helto-root.is-private .helto-private-text { opacity: 0; }
.helto-root.is-private:hover .helto-private img,
.helto-root.is-private:hover .helto-private-text { opacity: 1; }
```

### 4. Hard label mask (no layout shift)
When a label must reserve space but stay unreadable until explicitly revealed:
```css
.helto-root.is-private:not(.is-revealed) .helto-private-label {
  color: transparent !important;
  text-shadow: none !important;
}
```

### 5. Privacy status banner
Communicates the hidden state (`--helto-shadow-pop`, warm border/bg) so the
user knows content is concealed, not broken.

## JS-driven concealment

Some widgets hide via JS, not CSS classes — e.g. a placeholder image drawn over
the content, or `element.style.visibility = "hidden"` on panes plus an opaque
cover. When restyling:
- Keep the cover **opaque and dark** (use `--helto-bg` / `#0a0e16`), never a
  translucent or light fill.
- Don't remove the placeholder element or the visibility toggles.
- A dedicated near-black placeholder background (e.g. `#050505`) is acceptable
  and intentionally more concealing — leave it.

## Verification checklist (do this every time)

- [ ] Enter hide-mode: previews collapse/blur, text fields show nothing
      readable, peek-to-reveal works on hover only.
- [ ] Masked text field background **exactly matches** the unmasked field
      background (no faint ghost text).
- [ ] No selection, caret, or `::placeholder` text leaks while masked.
- [ ] JS covers/placeholders are still opaque and still toggled.
- [ ] You did not remove or rename any `!important` masking rule.
