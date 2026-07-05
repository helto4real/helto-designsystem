# Helto Design System

A portable dark UI design system for ComfyUI custom nodes, web panels, modals,
and dark-themed tool surfaces.

The visual contract is simple: dark navy surfaces, gold for selection and active
state, blue for focus rings, gradient buttons, system fonts, and tight 5-6px
radii. The system originated in the Video Timeline Director ComfyUI node and is
kept here so other repos can reproduce the same Helto look consistently.

## For AI agents

Start with [`AGENTS.md`](AGENTS.md). It is the contract for applying the design
system: the ten non-negotiable rules, the adoption path, and the definition of
done.

## Repository Contents

```
helto-designsystem/
|-- AGENTS.md
|-- LICENSE
|-- README.md
|-- docs/
|   |-- adoption-checklist.md
|   |-- components.md
|   `-- privacy.md
|-- examples/
|   `-- demo.html
`-- reference/
    `-- components.css
```

## How To Use

1. Read [`AGENTS.md`](AGENTS.md) first.
2. Ensure the Helto `--helto-*` token variables are available wherever the UI
   renders.
3. Copy component recipes from
   [`reference/components.css`](reference/components.css), keeping the token
   references and structural rules intact.
4. Use [`docs/components.md`](docs/components.md) for component anatomy and
   do/don't guidance.
5. If the UI hides or masks content, read [`docs/privacy.md`](docs/privacy.md)
   before changing anything.
6. Validate the result with
   [`docs/adoption-checklist.md`](docs/adoption-checklist.md).

## Core Rule

Gold is for selection and active state. Blue is for focus rings. Never swap
them.

## Reference Context

- `comfyui-helto-director` — origin of the system (`--htd-*` tokens in
  `web/timeline/renderer.js`).
- `comfyui-utils` — full application across many nodes/windows
  (`web/styles.css`, plus self-styled `web/load_video.js` and
  `web/video_comparer.js`).

## License

This project is licensed under the [MIT License](LICENSE).
