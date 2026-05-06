# tikz-figures

A [Claude Code](https://claude.com/claude-code) skill that turns textbook pages, written descriptions, or back-and-forth conversations with another AI into **clean, well-spaced TikZ diagrams** — compiled to PDF and opened directly in macOS Preview.

Tuned for the situation where you're studying something (physics, geometry, optics, mechanics) and need a legible diagram to anchor your understanding. Iteration on orientation and layout is expected; the skill is built around it.

## What it does

- Reads a textbook image, a textual description, or a chat thread, and produces a TikZ figure.
- Compiles in `/tmp` (no clutter in your home directory) and opens the PDF in Preview.
- Iterates with you on orientation (`"la espira tiene que estar inclinada hacia la derecha"`), layout (`"está ilegible, separá todo"`), and conventions.
- Ships with a calibrated preamble, layout patterns, and a documented list of TikZ pitfalls so first compiles usually succeed.

## Examples

Four figures generated in real study sessions, each in a different domain:

| Mechanics — block on incline with pulley | Optics — Snell's law refraction |
|:--:|:--:|
| ![](examples/plano_inclinado.png) | ![](examples/refraccion_snell.png) |
| **Kinematics — projectile motion** | **Electromagnetism — torque on a current loop** |
| ![](examples/movimiento_parabolico.png) | ![](examples/espira_torque.png) |

The `.tex` source for each is in [`examples/`](examples/).

## Installation

Clone into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/pi-na/learning-diagram-skill.git tikz-figures
```

Requirements: a working `pdflatex` (any TeX Live / MacTeX install) and macOS Preview (the skill calls `open -a Preview`). On Linux/Windows you can adapt the open command in `SKILL.md` to your viewer of choice.

## Usage

Once installed, the skill triggers automatically whenever you ask Claude Code for a diagram. Examples that activate it:

- *"Graficá en TikZ esta situación: un bloque de masa m en un plano inclinado a 30°…"*
- *"Convertí esta figura del libro a TikZ"* (with an attached image)
- *"Hacé un diagrama del momento dipolar de esta espira basándote en lo que me explicó la otra IA arriba"*
- *"Render this Snell's law setup in LaTeX"*

You don't need to say "TikZ" or "LaTeX" explicitly — the skill is tuned to trigger broadly on diagram requests.

## What's inside

```
tikz-figures/
├── SKILL.md                       # main skill: workflow, conventions, triggers
├── assets/
│   └── template.tex               # calibrated starter (preamble, styles, stubs)
├── references/
│   ├── pitfalls.md                # every compile error pattern + the exact fix
│   └── layout-patterns.md         # concrete coordinates for legends, side bands, ground hatching, measurement arrows, tinted media…
└── examples/                      # the four figures above + their .tex sources
```

The skill follows a four-phase workflow: **Understand → Plan layout → Write TikZ → Compile in /tmp**. Each phase prevents a specific failure mode that came up during real use (see `SKILL.md` for the rationale behind each).

## Design choices

A few opinionated defaults baked in, all driven by problems that showed up while building it:

- **Generous canvas** (`x=1.4cm, y=1.4cm`) — first compiles are almost always too cramped otherwise.
- **`amsmath` loaded by default** — saves a re-compile the first time a legend wants `\dfrac` or `\boxed`.
- **Spanish-language style names** (`cuerda`, `peso`, `rayo`, `campo`) — they don't collide with reserved TikZ keys (`tension`, `loop`, `opacity`) and read naturally in Spanish-language figures.
- **Calc-style offsets** (`($(P)+(0.4,0.4)$)`) instead of the `positioning` library — fewer dependencies and finer control.
- **Legend goes below-left**, ambient field arrows go in **side bands**, auxiliary indicators (torque rotation glyphs, ⊗/⊙) go **below-right** — this layout reliably keeps the central diagram uncluttered.

## Sharing & contributing

This is a personal study tool, but it's MIT-licensed and PRs are welcome — especially:

- New entries in `pitfalls.md` (compile errors with their fix)
- New patterns in `layout-patterns.md` (coordinate snippets that worked for a non-trivial figure)
- New worked examples in `examples/`

If you adapt it to non-Spanish or non-physics figures, the workflow generalizes — only the side-band field-arrow trick is physics-specific.

## License

MIT.
