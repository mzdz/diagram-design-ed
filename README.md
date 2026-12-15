# diagram-design-ed

A fork of [`cathrynlavery/diagram-design`](https://github.com/cathrynlavery/diagram-design) that produces diagrams on a **live Excalidraw canvas** instead of self-contained HTML/SVG.

The design methodology (type selection, visual philosophy, complexity budgets, taste gate) is kept intact. Only the production medium changed: from static HTML/SVG to the `excalidraw` MCP server and `.excalidraw` files.

## Why this fork

The original skill generates polished standalone HTML pages. We wanted:

- Editable deliverables (`.excalidraw`) that humans can refine by hand.
- Direct use of the Excalidraw MCP server for element CRUD, batching, and export.
- PNG/SVG snapshots only when explicitly asked.

## What changed

| Original | This fork |
|---|---|
| HTML/SVG output | `.excalidraw` canvas + optional PNG/SVG |
| Self-contained page | Collaboration-friendly Excalidraw scene |
| SVG primitives | Excalidraw rectangles, arrows, text, zones |
| Type reference SVG snippets | Layout intent only; redraw with Excalidraw elements |

## Installation

```bash
claude skill add https://github.com/mzdz/diagram-design-ed.git
```

This installs the skill as `diagram-design-ed`, avoiding a name clash with the original `cathrynlavery/diagram-design`.

Or clone into your project's `.claude/skills/` directory:

```bash
cd .claude/skills
git clone https://github.com/mzdz/diagram-design-ed.git
```

## Usage

1. Make sure the `excalidraw` MCP server / `excalidraw-skill` is available.
2. Load both `diagram-design-ed` and `excalidraw-skill`.
3. Describe the diagram you need; the skill selects a visual type and semantic pattern, then uses Excalidraw tools to draw it.

Entry points from the original skill are preserved:

- **Style guide gate** before the first diagram.
- **Type selector** for 45 visual types.
- **Semantic patterns** for behavior-driven diagrams.
- **Taste gate checklist** before delivery.

## File layout

```
.
├── SKILL.md                          # Skill instructions
├── README.md                         # This file
└── references/
    ├── style-guide.md                # Color tokens and node treatments
    ├── layout-budget.md              # Grid, spacing, complexity budget
    ├── semantic-patterns.md          # Behavior → visual type mapping
    ├── onboarding.md                 # First-time setup guide
    ├── profiles.md                   # Saved style profiles
    ├── type-*.md                     # One reference per visual type
    └── import-excalidraw.md          # Import/redraw existing .excalidraw files
```

## Dependencies

- [Excalidraw MCP server](https://github.com/excalidraw/mcp-excalidraw-server) or equivalent
- `excalidraw-skill` for canvas mechanics and CLI helpers

## License

MIT — same as the original [`cathrynlavery/diagram-design`](https://github.com/cathrynlavery/diagram-design).
