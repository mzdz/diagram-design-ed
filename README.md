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

Before this skill works, you need **Claude Code**, **an Excalidraw MCP server**, and a way to drive the canvas mechanics.

### 1. Claude Code with skill support

Make sure you are using a Claude Code version that supports project skills (`.claude/skills/`).

### 2. An Excalidraw MCP server

This is the actual canvas backend. The skill itself does not draw; it tells the MCP server what to draw.

| Flavor | Repository / install | Notes |
|---|---|---|
| Official app-style | [`excalidraw/excalidraw-mcp`](https://github.com/excalidraw/excalidraw-mcp) | Streams diagrams into the chat client. Can use remotely at `https://mcp.excalidraw.com` or install locally. |
| Local canvas (community) | [`yctimlin/mcp_excalidraw`](https://github.com/yctimlin/mcp_excalidraw) or `npm install -g mcp-excalidraw-server` | Runs a canvas at `http://127.0.0.1:3000`; matches the workflow described in `SKILL.md`. |

#### Register the MCP server in Claude Code

Add it to your `.mcp.json` (project-level) or user MCP config. Example for the local npm package on Windows:

```json
{
  "mcpServers": {
    "excalidraw": {
      "type": "stdio",
      "command": "cmd.exe",
      "args": ["/c", "mcp-excalidraw-server"]
    }
  }
}
```

On macOS/Linux:

```json
{
  "mcpServers": {
    "excalidraw": {
      "type": "stdio",
      "command": "mcp-excalidraw-server"
    }
  }
}
```

After editing `.mcp.json`, **reload Claude Code** so the MCP server connects.

### 3. Canvas mechanics helper

`diagram-design-ed` needs something to generate Excalidraw element JSON, take snapshots, and export `.excalidraw` files. You have two options:

**Option A — `mcp-excalidraw-server` bundled skill (recommended with the local server)**

If you installed `mcp-excalidraw-server`, it ships with a bundled agent skill. Install it with:

```bash
mcp-excalidraw-server install-skill
```

This drops the skill into `.claude/skills/excalidraw/` and is the easiest path.

**Option B — separate `excalidraw-skill`**

If you already have another `excalidraw-skill` source (e.g. `robonuggets/excalidraw-skill`), install it:

```bash
claude skill add <your-excalidraw-skill-source>
```

Either option works; you only need one.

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

### Option C: paste this prompt to any AI agent

If you want the AI to do the whole setup for you, copy the block below and paste it into Claude Code (or any agent that can run shell commands and edit files). It will install the skill, configure the Excalidraw MCP server, and verify everything.

```text
Install the diagram-design-ed skill for me.

Do the following steps in order. Stop and report any error exactly as written.

1. Clone https://github.com/mzdz/diagram-design-ed.git into `.claude/skills/diagram-design-ed`.
2. Make sure an Excalidraw MCP server is installed and registered:
   - Check if `mcp-excalidraw-server` is available. If not, run `npm install -g mcp-excalidraw-server`.
   - Add an entry named `excalidraw` to `.mcp.json`:
     - On Windows: `{ "type": "stdio", "command": "cmd.exe", "args": ["/c", "mcp-excalidraw-server"] }`
     - On macOS/Linux: `{ "type": "stdio", "command": "mcp-excalidraw-server" }`
   - If `.mcp.json` does not exist, create it with `{ "mcpServers": { "excalidraw": <config above> } }`.
3. Install the canvas mechanics helper:
   - Option A (preferred): run `mcp-excalidraw-server install-skill` to install the bundled skill.
   - Option B: install `excalidraw-skill` from your preferred source if you already have one.
4. Verify the setup:
   - Run `mcp-excalidraw-server status` and confirm the canvas is healthy.
   - List skills with `/skills` and confirm `diagram-design-ed` and the excalidraw helper are present.
5. Report back what was installed and whether all checks passed.

Do not draw anything yet; only install and verify.
```

## Verify everything is ready

1. List skills:

   ```
   /skills
   ```

   You should see `diagram-design-ed` and either `excalidraw` / `excalidraw-skill` (depending on which mechanics helper you installed).

2. Check the canvas is reachable:

   ```bash
   mcp-excalidraw-server status
   ```

   You should see a healthy response with a canvas URL like `http://127.0.0.1:3000`.

If both checks pass, you are ready.

## Quick start

Ask for a diagram naturally. The skill will pick a visual type, run the taste gate, and draw it:

> "Draw an architecture diagram of our three-tier IoT platform: edge gateways, RabbitMQ bus, and PostgreSQL + TDengine storage."

The deliverable is a `.excalidraw` file (by default next to your working docs) plus a canvas URL you can open for hand edits.

## Usage flow

1. Ensure the Excalidraw MCP server is connected and the mechanics helper (`excalidraw-skill` or the bundled skill) is loaded.
2. Load `diagram-design-ed`.
3. Describe the diagram you need.
4. The skill selects a visual type and semantic pattern.
5. It draws zones, nodes, and arrows on the Excalidraw canvas.
6. It runs the taste gate checklist, fixes layout, and exports.

Entry points from the original skill are preserved:

- **Style guide gate** before the first diagram in a new project.
- **Type selector** for 54 visual types.
- **Semantic patterns** for behavior-driven diagrams.
- **Taste gate checklist** before delivery.

## File layout

```
.
├── LICENSE                           # MIT license from upstream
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
| "Excalidraw MCP server not found" | Confirm the server is listed in `.mcp.json` and Claude Code has reloaded after the edit. |
| Canvas commands timeout or return "canvas unreachable" | Start the canvas with `mcp-excalidraw-server start` and check `mcp-excalidraw-server status`. |
| Drawings are not created | Verify the mechanics helper is loaded (`excalidraw-skill` or the skill installed by `mcp-excalidraw-server install-skill`). `diagram-design-ed` does not create elements by itself. |
| Name clash with `cathrynlavery/diagram-design` | This skill installs as `diagram-design-ed`. Remove or disable the original if both are present. |

## License

MIT — same as the original [`cathrynlavery/diagram-design`](https://github.com/cathrynlavery/diagram-design).
