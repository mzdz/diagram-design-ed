---
name: diagram-design-ed
description: Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machine, ER/data model, steps, timeline, git graph, swimlane, quadrant, radar/spider, polar chart, loop/flywheel, nested, tree, org chart, layer stack, exploded axonometric, axonometric plan, Venn, pyramid/funnel, bar chart, waterfall, treemap, heatmap, line chart, Gantt, scatter plot, high-level, process, medallion, data flow, DP integration, DP security matrix, Sankey, fishbone, Wardley map, kanban, user journey, service blueprint, deployment, dependency graph, UML class, story map, database schema, SBGN, requirement traceability, event modeling, unit grid, schedule network, packet structure, or procedure chart diagrams ON AN EXCALIDRAW CANVAS (output .excalidraw via the excalidraw MCP server, optional PNG/SVG export), with Mermaid and .excalidraw import. Fork of cathrynlavery/diagram-design (MIT) retargeted from HTML/SVG to Excalidraw.
license: MIT
metadata:
  version: "2.6-excalidraw.1"
---

# Diagram Design — Excalidraw edition

> **Fork notice.** Adapted from `cathrynlavery/diagram-design` v2.6 (MIT). The design methodology (type selection, philosophy, budgets, taste gate) is unchanged; the production medium changed from self-contained HTML/SVG to the **live Excalidraw canvas** driven by the `excalidraw` MCP server (`mcp-excalidraw-server`, canvas at `http://127.0.0.1:3000`). Medium-specific references (SVG primitives, animation, HTML export) were removed; type references under `references/type-*.md` keep their original SVG snippets — **treat those as layout intent only** and implement with Excalidraw elements per §6.
>
> Division of labor: this skill decides **what to draw and why it looks right**; the sibling `excalidraw-skill` owns **mechanics** (MCP tool calls, element JSON format, CLI, snapshots). Load both when drawing.

Create diagrams on the Excalidraw canvas with an editorial design system.

Fifty-four visual types. Semantic patterns describe behavior; type references describe layout.

---

## 0. First-time setup — style guide gate

**Before generating your first diagram in a new project, verify the style guide has been customized.**

Open [`references/style-guide.md`](references/style-guide.md) and check the default tokens. If they are still the shipped defaults (paper `#f5f5f5`, ink `#2d3142`, accent `#bf4520`), **pause and ask the user**:

> *"This is your first diagram in this project and the style guide is still default. Customize now? Options: (a) website URL, (b) installed skill, (c) local folder/design-system, (d) paste tokens, (e) keep default, (f) load saved profile."*

Then branch per [`references/onboarding.md`](references/onboarding.md); for **(f)** follow [`references/profiles.md`](references/profiles.md). Once customized (or the user explicitly chose default), skip this gate on later runs.

In this fork the style guide supplies **colors** (semantic roles → hex) and **sizing intent**; typography is constrained by Excalidraw's font set — see §5.

---

## 1. Philosophy

**The highest-quality move is usually deletion.**

- Every node represents a distinct idea. Two nodes that always travel together are one node.
- Every connection carries information. If the relationship is obvious from layout, remove the line.
- Accent is **editorial, not a flag.** 1–2 focal nodes per diagram. Using it on 5 nodes erases the signal.
- The schematic isn't done when everything is added. It's done when nothing can be removed.

**Target density: 4/10.** Above 9 nodes, it's probably two diagrams.

---

## 2. When to Use

Use for any visual type (§3) when a reader will learn more from a visual than from prose, a table, or a bulleted list.

**Don't use for:** quick unicode diagrams, lists (→ table), attribute-only before/after (→ table), one-shape "diagrams" (→ a sentence).

Before drawing, ask: *Would the reader learn more from this than from a well-written paragraph?* If no, don't draw.

---

## 3. Selection: semantic pattern, then visual type

When behavior, state, enforcement, or risk carries the meaning, first load [`references/semantic-patterns.md`](references/semantic-patterns.md) and choose one primary pattern. Then choose the nearest visual type for layout. If no pattern matches, choose the type directly.

| Behavioral trigger | Semantic pattern → nearest type |
|---|---|
| Fan-in, queue depth, finite capacity, bottleneck | **Fan-in queue / bottleneck** → Data flow |
| Repeated Question / Input / Governance / Output slots across stages | **Stage framework with semantic slots** → Process |
| Conversation or loose input becomes a structured durable artifact | **Unstructured input → structured artifact** → Data flow |
| Two rule traces need pass/fail/skipped/not-reached and first divergence | **Paired policy-evaluation traces** → Flowchart |
| Trust boundaries plus permitted/forbidden ingress or deploy paths | **Secure paved road** → Architecture |
| Controls grouped by where they are enforced | **Governance / control catalog** → Layer stack |
| Defenses compensate for prior gaps and residual risk propagates | **Compensating security layers** → Layer stack |
| Hierarchical, ID-addressable decomposition needing per-block I/O | **Traceable block decomposition** → Tree |
| One subject progresses through phases, waits, retries, cancellation | **Lifecycle phase map** → State Machine |

The pattern owns semantic primitives and its tighter budget; the type owns layout grammar.

### Visual-type guide (54)

| If you're showing… | Use | Reference |
|---|---|---|
| Components + connections in one snapshot; nested admin vs traffic scopes | **Architecture** | [type-architecture.md](references/type-architecture.md) |
| Structural change between synchronized Before / After topologies, with a Changes ledger | **Architecture delta** | [type-architecture-delta.md](references/type-architecture-delta.md) |
| Legacy IT landscape by phase or department; shows the *before* state | **IT current-state** | [type-it-state.md](references/type-it-state.md) |
| Decision logic with branches | **Flowchart** | [type-flowchart.md](references/type-flowchart.md) |
| Time-ordered messages between actors | **Sequence** | [type-sequence.md](references/type-sequence.md) |
| States + transitions + guards | **State machine** | [type-state.md](references/type-state.md) |
| Entities + fields + relationships | **ER / data model** | [type-er.md](references/type-er.md) |
| A short ordered method with numbered stages, icons, and brief explanations | **Steps** | [type-steps.md](references/type-steps.md) |
| Events positioned in time | **Timeline** | [type-timeline.md](references/type-timeline.md) |
| Branching models, release and hotfix flows, backports, rebase vs merge | **Git graph** | [type-git-graph.md](references/type-git-graph.md) |
| Cross-functional process with handoffs | **Swimlane** | [type-swimlane.md](references/type-swimlane.md) |
| Two-axis positioning / prioritization | **Quadrant** | [type-quadrant.md](references/type-quadrant.md) |
| Multiple entities scored across 3–5 quantitative criteria | **Radar / Spider** | [type-radar.md](references/type-radar.md) |
| One quantitative series across cyclic categories; angle=category, radius=magnitude | **Polar chart** | [type-polar.md](references/type-polar.md) |
| Reinforcing cycle; the last step feeds the first and a hub accumulates state | **Loop** | [type-loop.md](references/type-loop.md) |
| Hierarchy through containment / scope | **Nested** | [type-nested.md](references/type-nested.md) |
| Parent → children relationships | **Tree** | [type-tree.md](references/type-tree.md) |
| Human/agent/team ownership, reporting, routing, escalation | **Org chart** | [type-org-chart.md](references/type-org-chart.md) |
| Stacked abstraction levels | **Layer stack** | [type-layers.md](references/type-layers.md) |
| Parts of one object pulled apart along one axis: a teardown, an unboxing, assembly order | **Exploded axonometric** | [type-exploded.md](references/type-exploded.md) |
| One floor or site seen from above at an angle: rooms with furniture, buildings by phase | **Axonometric plan** | [type-axonometric-plan.md](references/type-axonometric-plan.md) |
| Overlap between sets | **Venn** | [type-venn.md](references/type-venn.md) |
| Ranked hierarchy or conversion drop-off | **Pyramid / funnel** | [type-pyramid.md](references/type-pyramid.md) |
| Quantitative comparison across categories | **Bar chart** | [type-bar.md](references/type-bar.md) |
| A start total bridged to an end total by signed contributions (budget bridge, headcount deltas) | **Waterfall** | [type-waterfall.md](references/type-waterfall.md) |
| Part-of-whole where the relative sizes are the story | **Treemap** | [type-treemap.md](references/type-treemap.md) |
| Cross-tabulated data; fill encodes value per cell | **Heatmap** | [type-heatmap.md](references/type-heatmap.md) |
| Continuous trends over time, change between exactly two states (slopegraph), one distribution per series (ridgeline), or rank movement across several snapshots (bump) | **Line chart** | [type-line.md](references/type-line.md) |
| Tasks and phases on a timeline | **Gantt** | [type-gantt.md](references/type-gantt.md) |
| Correlation or distribution of two variables; bubble (three variables), beeswarm (one variable, dot per item), and box plot (five-number summary per group) variants | **Scatter plot** | [type-scatter.md](references/type-scatter.md) |
| End-to-end data stack on a container cluster | **High-Level** | [type-high-level.md](references/type-high-level.md) |
| Multi-actor sequential process with data handoffs | **Process** | [type-process.md](references/type-process.md) |
| Multi-tier data storage with quality levels and access policies | **Medallion** | [type-medallion.md](references/type-medallion.md) |
| Role-scoped data flow: who does what at each pipeline step | **Data flow** | [type-data-flow.md](references/type-data-flow.md) |
| Integration topology of a data platform — sources → core → consumers | **DP integration** | [type-dp-integration.md](references/type-dp-integration.md) |
| Per-role / per-component access permissions matrix | **DP security matrix** | [type-dp-security-matrix.md](references/type-dp-security-matrix.md) |
| A quantity splitting and merging across stages, band width = amount | **Sankey** | [type-sankey.md](references/type-sankey.md) |
| Causes of one observed effect, grouped by category (root-cause analysis) | **Fishbone** | [type-fishbone.md](references/type-fishbone.md) |
| Value chain against evolution — what to build, buy, and what is moving | **Wardley map** | [type-wardley.md](references/type-wardley.md) |
| Work-in-progress by state, with WIP limits and blocked items | **Kanban** | [type-kanban.md](references/type-kanban.md) |
| What a person does across stages of an experience, and how it feels | **User journey** | [type-journey.md](references/type-journey.md) |
| What the customer does vs what the service hides, across stages, with a line of visibility | **Service blueprint** | [type-service-blueprint.md](references/type-service-blueprint.md) |
| Where software runs — zones, hosts, artifacts, replicas, ports | **Deployment** | [type-deployment.md](references/type-deployment.md) |
| What depends on what, with fan-in and cycles a tree cannot express; arc diagram (nodes on a line, height is skip-span) variant | **Dependency graph** | [type-dependency.md](references/type-dependency.md) |
| Classes with operations, inheritance, composition (other UML routes elsewhere) | **UML class** | [type-uml-class.md](references/type-uml-class.md) |
| Narrative backbone sliced into releases, with the cut line | **Story map** | [type-story-map.md](references/type-story-map.md) |
| Physical tables: SQL types, constraints, indexes, column-level FKs | **Database schema** | [type-db-schema.md](references/type-db-schema.md) |
| A biological process as a bipartite species/process graph | **SBGN** | [type-sbgn.md](references/type-sbgn.md) |
| Source requirements, design elements, and tests linked by stable IDs, with gaps explicit | **Requirement traceability** | [type-requirement-traceability.md](references/type-requirement-traceability.md) |
| Commands, resulting events, and read models across ordered stages | **Event modeling** | [type-event-modeling.md](references/type-event-modeling.md) |
| One bounded whole counted in equal discrete units out of 100 | **Unit Grid** | [type-unit-grid.md](references/type-unit-grid.md) |
| Task precedence, critical paths and total float from durations | **Schedule network** | [type-schedule-network.md](references/type-schedule-network.md) |
| Fixed-width packet fields positioned and sized by bit offsets and lengths | **Packet structure** | [type-packet-structure.md](references/type-packet-structure.md) |
| People and paperwork through an administrative procedure: handoffs, delays, inspections, filing (AFMAN 38-102 symbols) | **Procedure chart** | [type-procedure-chart.md](references/type-procedure-chart.md) |

Rules of thumb: if a 3-column table communicates the same thing, pick the table; if two types seem useful, pick the dominant axis; past the complexity budget (§7), split into overview + detail.

**Always load the chosen type reference before drawing.** When routed above, also load `semantic-patterns.md`.

### Confirm before drawing

Before drawing, state the plan in one short message: the chosen visual type (and semantic pattern, if routed), the canvas size, and anything the complexity budget (§7) will force out. If the user is reachable, let them redirect before you draw; if not, proceed and note the assumptions.

---

## 4. Universal Anti-patterns

These mark "AI slop" schematics of any type:

| Anti-pattern | Why it fails |
|---|---|
| Identical boxes for every node | Erases hierarchy |
| Legend floating inside the diagram area | Collides with nodes — put it top-left as free-standing text |
| Accent color on every "important" node | Accent is 1–2 editorial focal points, not a signaling system |
| Reproducing Mermaid's auto layout | Imports automatic spacing and routing instead of making an editorial layout |
| Labels on background zone rectangles | Excalidraw centers the bound label in the middle of the zone, overlapping everything inside — use free-standing text at the zone's top corner |
| Long diagonal arrows crossing unrelated zones | Spaghetti. Keep arrows within a tier, or route along an empty corridor |
| An arrow label on every arrow | Visual noise; label only when protocol/port/direction is genuinely essential (≤14 chars) |
| Any breach of the six §6 connector rules | Automatic fail |

Type-specific anti-patterns live in each type reference linked in the guide.

---

## 5. Design System

**The design system is skinnable.** [`references/style-guide.md`](references/style-guide.md) is the single source of truth for colors and semantic roles (`paper`, `ink`, `muted`, `accent`, `link`, …). Excalidraw elements accept arbitrary hex for `backgroundColor`/`strokeColor`, so the palette ports directly.

### Semantic roles (at a glance)

| Role | Purpose | Excalidraw target |
|---|---|---|
| `paper`, `paper-2` | Canvas / zone backgrounds | zone rectangle `backgroundColor` |
| `ink` | Primary text / stroke | `strokeColor` |
| `muted`, `soft` | Secondary text, default arrows | arrow `strokeColor`, sublabels |
| `rule` | Zone hairline borders | zone `strokeColor`, dashed for boundary zones |
| `accent`, `accent-tint` | 1–2 focal elements per diagram | node `backgroundColor` / `strokeColor` |
| `link` | HTTP/API calls, external arrows | arrow `strokeColor` |

**Focal rule:** `accent` goes on 1–2 elements max. Everything else is `ink` / `muted` / `soft`.

**Node treatments:** fill/stroke pairs per role (focal, backend/API/step, store/state, external/cloud, input/user, optional/async, security/boundary) — see [style-guide.md § Node type → treatment](references/style-guide.md#node-type--treatment). Prefer `fillStyle: "solid"` for a crisp editorial look; the default hachure fill reads as sketch.

**Typography — Excalidraw mapping** (the upstream Geist/Instrument pairing doesn't exist on the canvas):

| Role | Excalidraw `fontFamily` | Size |
|---|---|---|
| Diagram title | `nunito` (6) | 28 |
| Node names | `helvetica` (2) | 16–20 |
| Technical sublabels (ports, URLs, commands) | `cascadia` (3) | 12–14 |
| Zone labels / eyebrows | `helvetica` (2), role-tinted `strokeColor` | 14–16 |
| Annotation callouts | `nunito` (6) | 16 |

If the user explicitly wants the hand-drawn whiteboard feel, use `virgil` (1, the Excalidraw default) throughout instead — that is a deliberate skin choice, not an accident.

**Non-Latin labels:** CJK renders in a system fallback for every Excalidraw font; keep CJK text short and verify with a screenshot (§9).

---

## 6. Excalidraw Primitives & Connector Rules

Universal building blocks, implemented with the MCP element format (see `excalidraw-skill` for the full field reference):

- **Zone** (layer/grouping): background rectangle, `fillStyle: solid`, light role-tinted fill, hairline or dashed `strokeColor`. **Never put `text` on a zone rectangle** — add a free-standing text element at its top-left corner (12px inset).
- **Node:** rectangle (or ellipse/diamond where the type grammar says so) with a bound label via `text`; sublabel as a second line inside the label or a separate small text below.
- **Arrow:** bind with `startElementId`/`endElementId` — Excalidraw auto-routes to element edges and re-routes when boxes move. `muted` by default, `accent` for the headline path, `link` for external calls, `strokeStyle: "dashed"` for optional/async/registration paths. Arrow labels auto-mask the line; keep them ≤14 characters.
- **Elbows and curves:** pass explicit `points` with intermediate waypoints to route around obstacles; `roundness: {"type": 2}` smooths. Use these to honor the connector rules below when auto-routing violates them.

### Mandatory connector rules

Non-negotiable, and §9 checks each one:

1. **No diagonals through tiers.** Straight arrows only when endpoints share an axis (same column or row); otherwise route with an elbow waypoint. Bound auto-routes that slant across a zone boundary must be re-routed.
2. **Label discipline.** Arrow labels ≤14 chars, only when essential. Excalidraw masks the line behind the label automatically — but if the label midpoint lands on a *node*, re-route or drop the label.
3. **No overlaps.** Offset parallel routes; two arrows may not share a visible path. One bridge/hop at an unavoidable single crossing.
4. **Fan attach points.** Multiple arrows into one box edge should land at visibly distinct points; if auto-routing stacks them, nudge with a waypoint.
5. **No transit behind a non-endpoint box.** Re-route around it, or (unavoidable case only) use a dashed stroke and say so.
6. **Draw order.** Create zone rectangles first, then nodes, then arrows — later elements render on top.

---

## 7. Layout & Spacing

Structural geometry sits on a 4px grid: node origins, widths, heights, gaps, and padding divide by 4. Allowed values and page layout: [`references/layout-budget.md`](references/layout-budget.md).

Excalidraw-specific sizing (from `excalidraw-skill`, restated because they interact with the grid):

- Vertical spacing between tiers: 80–120px (multiples of 4: 80/96/120)
- Horizontal spacing between siblings: 40–60px minimum
- Node width: `max(160, labelCharCount × 12)`, rounded up to a multiple of 4
- Node height: 60 single-line label, 80 two-line
- Zone padding: 50px around contained elements on all sides

### Complexity budget (per diagram)

| Limit | Rule |
|---|---|
| Max nodes | 9 |
| Max arrows / transitions | 12 |
| Max accent elements | 2 |
| Max annotation callouts | 2 |

Per-type limits: [layout-budget.md § Complexity budget](references/layout-budget.md#complexity-budget-per-diagram). If you exceed, split into overview + detail diagrams.

---

## 8. Summary Card Pattern

Don't default to 3 identical cards. Vary widths (e.g. 1.1fr / 1fr / 0.9fr proportions), zone-tinted backgrounds with hairline borders, no decoration. Details: [layout-budget.md § Summary Card Pattern](references/layout-budget.md#summary-card-pattern).

---

## 9. Pre-Output Checklist (Taste Gate)

Run before delivering any diagram. Mechanical verification is `get_canvas_screenshot` (headless) — view the PNG and check:

**Type fit:**

- [ ] If behavior matters, chose one semantic pattern before the visual type and loaded `semantic-patterns.md`?
- [ ] Right visual type (§3)? Loaded its type reference?
- [ ] Stated type, pattern, size, and planned cuts before drawing — confirmed or assumptions noted?
- [ ] Would a table / paragraph do the same job? (If yes — don't draw.)

**Remove test:**

- [ ] Can I remove any node? Merge any two? Remove any arrow? Remove any label?

**Signal:**

- [ ] Accent on ≤2 elements?
- [ ] Legend (if any) is free-standing text at a corner, covering every treatment used and nothing extra?
- [ ] Within the §7 complexity budget?

**Excalidraw technical:**

- [ ] §6 rule 1: no diagonal slants through tiers?
- [ ] §6 rule 2: every arrow label ≤14 chars, none overlapping a node?
- [ ] §6 rule 3: no overlapping/stacked connectors?
- [ ] §6 rule 4: distinct attach points on shared edges?
- [ ] §6 rule 5: no transit behind a non-endpoint box?
- [ ] §6 rule 6: zones created before nodes, arrows last?
- [ ] All label text fully visible (no truncation)? Node widths ≥ `max(160, chars × 12)`?
- [ ] No bound labels on background zone rectangles?
- [ ] Node origins, dimensions, gaps, padding on the 4px grid?
- [ ] Screenshot taken **after the final mutation** — the canvas is the deliverable, never trust a pre-edit screenshot?

---

## 10. Production Workflow (Excalidraw)

1. **Plan the coordinate grid** — tiers, lanes, and x-positions on paper before writing JSON.
2. Optional fresh start: `snapshot_scene` (safety) → `clear_canvas`.
3. **One batch**: `batch_create_elements` with custom `id`s — zones first, then nodes, then arrows (§6 rule 6).
4. **Verify**: `get_canvas_screenshot` → run §9 → fix with `update_element`/`delete_element` (or a fresh batch for structural changes) → re-screenshot.
   - **Elbow waypoints need the CLI**: MCP schemas don't carry `points`; write a patch file and run `excalidraw-canvas apply patch.json` (`{"update": [{"id": "a1", "set": {"x":…,"y":…,"points":[[0,0],…]}}]}`).
   - **Order matters: fix node sizes before setting arrow waypoints.** Resizing/moving a bound endpoint makes the canvas re-route that arrow to a straight 2-point line, silently discarding your waypoints — after any node geometry fix, re-apply the arrow patch.
5. **Deliver**: `export_scene` to a `.excalidraw` file at the path the user names (default: alongside the task's working docs). Tell the user the canvas URL `http://127.0.0.1:3000` for hand edits — bound arrows re-route automatically when they drag boxes.
6. PNG/SVG only when asked: `export_to_image` / `get_canvas_screenshot --out`. Never produce image exports unprompted.

For `.excalidraw` import/redraw requests, follow [`references/import-excalidraw.md`](references/import-excalidraw.md). For Mermaid sources: `create_from_mermaid` gives a starting layout only — treat it as an import (discard auto-layout, redraw to §6/§7) unless the user asked for a quick sketch.
