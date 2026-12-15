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

## Prerequisites

You need **three** things installed before this skill works:

1. **Claude Code** with skill support.
2. **An Excalidraw MCP server** — the actual canvas backend.
3. **`excalidraw-skill`** — the sibling skill that handles canvas mechanics (element JSON, batching, snapshots, CLI helpers).

### Choose an Excalidraw MCP server

| Flavor | Repository / URL | Notes |
|---|---|---|
| Official app-style | [`excalidraw/excalidraw-mcp`](https://github.com/excalidraw/excalidraw-mcp) | Streams diagrams into the chat client. Can use remotely at `https://mcp.excalidraw.com` or install locally. |
| Local canvas (community) | [`yctimlin/mcp_excalidraw`](https://github.com/yctimlin/mcp_excalidraw) | Runs a canvas at `http://127.0.0.1:3000`; matches the workflow described in `SKILL.md`. Also published to npm as `mcp-excalidraw-server`. |

Pick **one** and add it to your Claude Code MCP servers (via `.mcp.json` or `claude mcp add`).

### Install excalidraw-skill

`diagram-design-ed` calls `excalidraw-skill` for canvas mechanics. Install it alongside this skill:

```bash
claude skill add <your-excalidraw-skill-source>
```

If you do not have a specific source, use the same repository/kit that provided your Excalidraw MCP server.

## Installation

### Option A: `claude skill add` (recommended)

```bash
claude skill add https://github.com/mzdz/diagram-design-ed.git
```

This installs the skill as `diagram-design-ed`, avoiding a name clash with the original `cathrynlavery/diagram-design`.

### Option B: manual clone

```bash
cd .claude/skills
git clone https://github.com/mzdz/diagram-design-ed.git
```

After installing, **reload Claude Code** so the skill is discovered.

## Verify it is loaded

In Claude Code, run:

```
/skills
```

You should see `diagram-design-ed` in the list. If you also see `excalidraw-skill` and your Excalidraw MCP server is connected, you are ready.

## Quick start

Ask for a diagram naturally. The skill will pick a visual type, run the taste gate, and draw it:

> "Draw an architecture diagram of our three-tier IoT platform: edge gateways, RabbitMQ bus, and PostgreSQL + TDengine storage."

The deliverable is a `.excalidraw` file (by default next to your working docs) plus a canvas URL you can open for hand edits.

## Usage flow

1. Load `diagram-design-ed` and `excalidraw-skill`.
2. Describe the diagram you need.
3. The skill selects a visual type and semantic pattern.
4. It draws zones, nodes, and arrows on the Excalidraw canvas.
5. It runs the taste gate checklist, fixes layout, and exports.

Entry points from the original skill are preserved:

- **Style guide gate** before the first diagram in a new project.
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

## Troubleshooting

| Symptom | Fix |
|---|---|
| Skill does not appear in `/skills` | Reload Claude Code; check that `SKILL.md` is directly under `.claude/skills/diagram-design-ed/`. |
| "Excalidraw MCP server not found" | Confirm the MCP server is running and listed in your Claude Code MCP configuration. |
| Drawings are not created | Verify `excalidraw-skill` is also loaded; `diagram-design-ed` does not create elements by itself. |
| Name clash with `cathrynlavery/diagram-design` | This skill installs as `diagram-design-ed`. Remove or disable the original if both are present. |

## License

MIT — same as the original [`cathrynlavery/diagram-design`](https://github.com/cathrynlavery/diagram-design).
