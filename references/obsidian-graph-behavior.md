# Obsidian Graph View: Behavior Spec to Reproduce

Labels: **A** confirmed (Obsidian help: https://obsidian.md/help/plugins/graph) · **B** historical · **C** community hypothesis · **D** our recommendation. Anything marked D is how to *build* it, not how Obsidian does it.

## Contents
1. Graph structure
2. Navigation and interaction
3. Filters and groups
4. Visual styling
5. Local graph
6. Essential vs optional
7. Behaviors Obsidian does not document

---

## 1. Graph structure

| Behavior | Status | How to reproduce |
|---|---|---|
| Notes are nodes (circles) | A | One node per document/entity with a stable string id. |
| Internal links are edges (lines) | A | One edge per resolved link. Store as `{source, target}` ids, not object refs, so data can be patched. |
| Node size grows with number of notes that reference it | A (direction only; the scaling curve is undocumented) | D: `r = base + k * sqrt(inDegree)` or `log1p`. Sub-linear keeps hubs from swallowing the screen. Cap max radius. Expose a global node-size multiplier. |
| Orphans (no links) | A (toggle exists) | Keep them as nodes; filter by `degree === 0`. They need a centering force or they drift away. |
| Disconnected components | A (implied by orphans/clusters) | Repulsion is global, so components push apart; centering must keep them in view. See physics reference. |
| Non-existent link targets ("existing files only" toggle) | A | Model unresolved targets as nodes flagged `exists:false`; hide by default if the product wants parity. |
| Tags and attachments as optional node categories | A (toggles) | Node `kind: note | tag | attachment | ...`, filtered by kind. |
| Updates when files/links change | Implied (Obsidian is live) | D: diff incoming data against current nodes/edges; add/remove/patch only changed items; reheat gently. See architecture reference. |

## 2. Navigation and interaction

| Behavior | Status | Notes / D guidance |
|---|---|---|
| Zoom by scroll wheel or `+` / `-` keys | A | D: zoom anchored to cursor (world point under cursor stays fixed). Clamp min/max. Ease keyboard zoom. |
| Pan by mouse drag or arrow keys; Shift+arrows faster | A | D: drag on empty canvas pans; arrow-key pan with larger step on Shift. |
| Hover highlights the node's connections | A | D: compute neighbor set once per hover change, not per frame. Set `hovered`, `neighbors`, `incidentEdges`. |
| Unrelated nodes/edges dim while hovering | Widely observed; official page says only "highlights" | D: dim non-neighbors to ~15–25% alpha, keep neighbors and incident edges at full. Transition ~100–150 ms, not instant. |
| Click opens the note | A | D: separate click from drag by a movement threshold (e.g. 4 px) and duration, otherwise drags open notes accidentally. |
| Right-click context menu with note actions | A | D: emit `contextmenu(node, event)`; let the host app populate the menu. |
| Drag nodes | Observed in practice (not on the help page) | D: pin node to pointer, reheat low, release on pointer-up. See physics reference. |
| Keyboard navigation of nodes | Not documented | D (optional): Tab/arrow moves focus among neighbors, Enter opens, Esc clears. Required for accessibility in your own product. |
| Smooth camera transitions | Not documented | D: tween camera (center, zoom) with ease-out over 250–400 ms for "focus on node", "fit to graph". Cancel on user input. |
| Time-lapse animation | A | Optional: sort nodes by creation time, reveal progressively, let physics settle as nodes appear. |

## 3. Filters and groups

| Behavior | Status | Notes |
|---|---|---|
| Search files filter | A | Query string selects visible nodes. Obsidian defers operator syntax to its Search page. D: start with plain substring on name/path; add `path:`, `tag:`, `file:`, `-exclusion` only if the host data supports them. |
| Tags toggle | A | Filter by `kind`. |
| Attachments toggle | A | Filter by `kind`. |
| Existing files only | A | Filter by `exists`. |
| Orphans toggle | A | Filter by degree after other filters (decide and document: orphan relative to filtered graph or full graph; Obsidian's rule is undocumented). |
| Excluded files patterns (global) | A | Excluded nodes never enter the graph at all (apply before layout). |
| Groups: query → color | A | Ordered list of `{query, color}`. D: first match wins (as a community plugin documents for its own groups, **A for that plugin only**); unmatched nodes get default color. |
| Clear active vs inactive distinction | Observed | D: inactive = filtered-out or dimmed; filtered-out nodes should leave the simulation (or be frozen), not merely become invisible, otherwise hidden nodes keep pushing visible ones. |

Filter pipeline recommendation (D, mirrors one plugin's documented order **A for that plugin**): exclusions → kind toggles/existing-only → search → orphan filter → groups (coloring) → hover/selection dimming. Dimming is a *presentation* state, never a data filter.

## 4. Visual styling

| Setting | Obsidian status | D guidance |
|---|---|---|
| Arrows toggle | A | Draw arrowheads at the target end, offset by target radius. Cull at low zoom. |
| Text fade threshold | A (control exists; mapping undocumented) | D: label alpha = smoothstep over zoom scale, shifted by a threshold; also by node importance (hubs show labels sooner). |
| Node size | A | Global multiplier on computed radius. |
| Link thickness | A | Global multiplier. Keep hairline at low zoom so edges don't become a solid mass. |
| Colors, background, contrast | Theme-driven | D: read colors from CSS variables/theme tokens; ensure edge-to-background contrast ≥ about 3:1 for visibility of structure and ≥ 4.5:1 for labels. |
| States | Observed (hover, highlighted) | Define five explicit states: default, hover, selected/active, neighbor-of-hover, dimmed. Each maps to color, alpha, radius multiplier, label visibility. Keep one table in code. |

## 5. Local graph (A)

- Opened via "Open local graph"; shows notes connected to the active note.
- Supports all global graph settings.
- Depth slider: each level adds notes connected to the previous level.

D implementation: BFS from the active node over the (undirected, or user-selected incoming/outgoing) adjacency, up to depth `d`. Reuse the same graph model and renderer with a different subgraph selector. Follow the active note (re-root on active change) and keep node positions for nodes that remain, so the view doesn't re-explode. Obsidian also exposes incoming/outgoing/neighbor-link switches in the local view (forum bug report, **C/observational**).

## 6. Essential vs optional

Essential (parity with documented core): nodes/edges; in-degree size; zoom/pan; hover highlight with dimming; click-open; context menu hook; search filter; tag/attachment/orphan/existing toggles; color groups; arrows; text fade; node size; link thickness; four force controls (center, repel, link force, link distance); restore defaults; local graph + depth.

Optional (do only on request): time-lapse; pinning/persistence; 2.5D/3D; community detection coloring; search fly-to; auto-fit camera; node preview cards; saved profiles; typed/colored link kinds; minimap.

## 7. Behaviors Obsidian does not document (do not claim)

Exact force equations, integrator, damping, cooling, spatial index; label placement algorithm; initial layout; how slider values scale; max supported nodes; whether size is linear in in-degree; whether physics runs in a worker. Say "unknown" and use `physics-and-simulation.md` for D-grade defaults.
