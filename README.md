# Helto Design System

A portable, dark-themed UI design system for ComfyUI custom nodes and web tool
panels. **Navy surfaces, a gold accent for selection/active state, a blue ring
for focus, gradient buttons, system fonts, tight 5–6px radii.** It originates
from the "Video Timeline Director" ComfyUI node and is generalized here so any
repo — or any AI agent working in one — can reproduce the look exactly.

## For AI agents

Start with **[`AGENTS.md`](AGENTS.md)** — it is the contract (the 10 rules, how
to apply, definition of done). Then pull what you need from the reference and
docs below.

## Layout

```
helto-designsystem/
├── AGENTS.md                  ← read first: rules + how to apply
├── README.md                  ← this file
├── reference/
│   ├── tokens.css             ← canonical design tokens (copy verbatim)
│   └── components.css          ← copy-paste recipes for every primitive
├── docs/
│   ├── tokens.md              ← token roles + alias mapping (--htd-*, comfyui-utils)
│   ├── components.md          ← per-component rules + do/don't
│   ├── privacy.md             ← MANDATORY hide-mode / masking rules
│   └── adoption-checklist.md  ← step-by-step for a new repo
└── examples/
    └── demo.html              ← self-contained working demo (open in a browser)
```

## Quick start

1. Copy [`reference/tokens.css`](reference/tokens.css) into your project so the
   `:root` variables exist where the UI renders.
2. Copy the primitives you need from
   [`reference/components.css`](reference/components.css); keep the token
   references intact.
3. Open [`examples/demo.html`](examples/demo.html) to see the target.
4. If your UI hides content, read [`docs/privacy.md`](docs/privacy.md) and keep
   every masking rule working.
5. Validate with [`docs/adoption-checklist.md`](docs/adoption-checklist.md).

## The one rule that matters most

**Gold = selection/active. Blue = focus. Never swap them.** Everything else
follows from the tokens.

## Reference implementations

- `comfyui-helto-director` — origin of the system (`--htd-*` tokens in
  `web/timeline/renderer.js`).
- `comfyui-utils` — full application across many nodes/windows
  (`web/styles.css`, plus self-styled `web/load_video.js` and
  `web/video_comparer.js`).
