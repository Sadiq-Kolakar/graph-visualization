# Architecture and Implementation

Labels: **A** confirmed (scoped to cited source) · **D** recommendation. Obsidian's internal architecture is not public; this file is entirely engineering recommendation except where a plugin's documented structure is cited.

## Contents
1. Layering and responsibilities
2. Communication contracts
3. Data model
4. Data updates and synchronization
5. Filtering and grouping
6. Camera and viewport
7. Interaction state machine
8. Configuration and state
9. Adapting to an existing codebase
10. Implementation order
11. Documented examples to learn from

---

## 1. Layering

Eight parts, loosely coupled. If the project already has most of these, map your plan onto them and fill gaps; do not restructure for tidiness.

| # | Part | Owns | Must not know about |
|---|---|---|---|
| 1 | Graph data model | nodes, edges, adjacency, ids, kinds, derived metrics (degree, radius inputs) | renderer, camera, simulation |
| 2 | Layout/physics | positions, velocities, forces, alpha, pins | drawing, pointer events, DOM |
| 3 | Renderer | drawing nodes/edges/labels from positions + visual state | how positions are computed |
| 4 | Camera/viewport | pan/zoom transform, fit/focus tweens, screen↔world conversion | graph semantics |
| 5 | Interaction | pointer/keyboard → intents (hover, select, drag, open, context menu) | drawing details |
| 6 | Filtering & grouping | which nodes/edges are active; group → color mapping | physics internals |
| 7 | State & config | user settings, defaults, persistence, selection/hover state | rendering |
| 8 | Sync | bringing external data changes into the model via diffs | UI |

Rule (D): dependencies point one way: Interaction → (State, Camera, Layout API) → Model; Renderer reads Model + Layout positions + State; Layout reads Model. The renderer never writes positions; physics never touches draw objects.

## 2. Communication contracts

Prefer data and events over references:

- **Positions**: a flat typed array `positions: Float32Array [x0,y0,x1,y1,...]` indexed by a stable node index. This works in-thread or across a worker boundary.
- **Index mapping**: `idToIndex: Map<string, number>`. Re-pack indices only when nodes are added/removed, and broadcast the new mapping.
- **Commands to layout**: `setNodes/patch`, `setLinks`, `setForces(config)`, `pin(id, x, y)`, `release(id)`, `reheat(alpha)`, `pause/resume`.
- **Events from layout**: `tick(positions)`, `settled`.
- **Events from interaction**: `hover(id|null)`, `select(id)`, `open(id)`, `contextmenu(id, point)`, `dragStart/dragMove/dragEnd(id, worldPoint)`, `viewChanged(camera)`.
- **Visual state**: one object `{hoveredId, selectedId, neighborSet, dimmedSet?, filterVersion, groupColors}` the renderer reads each frame; it never mutates it.

Why: this lets you swap d3-force for a worker/WASM engine, or SVG for WebGL, without touching other layers. In a documented example, the Graph+ engine takes nodes/edges/view state from a consumer and returns an interactive surface, while the consumer keeps data and persistence (A, https://github.com/woodamsclark/graph-plus).

## 3. Data model

```ts
type NodeKind = 'note' | 'tag' | 'attachment' | 'unresolved' | string;
interface GNode { id: string; label: string; kind: NodeKind; exists?: boolean;
                  tags?: string[]; path?: string; created?: number; props?: Record<string, unknown>;
                  // derived, not authoritative:
                  inDegree?: number; outDegree?: number; }
interface GEdge { id: string; source: string; target: string; kind?: string; }
```

- Edge ids: `source→target[#kind]`. Dedupe multi-links or keep a `count` for weight.
- Derived metrics (degree, radius) live in a cache keyed by node id, recomputed on diff, not each frame.
- Preserve layout-related state (x, y, pinned) separately from domain data so data refreshes don't wipe positions.
- Unresolved link targets: either synthetic nodes `kind:'unresolved'` or omitted per filter.

## 4. Data updates and synchronization

1. Subscribe to source change events (file watcher, store, API). Coalesce bursts per frame or 100–250 ms.
2. Build the new snapshot of ids and edges (or receive deltas).
3. Diff: `{addedNodes, removedNodes, changedNodes, addedEdges, removedEdges}`.
4. Apply to the model; update derived caches for touched nodes and their neighbors only (degree changes ripple one hop).
5. Send a patch to the layout engine; seed new nodes near a connected neighbor with small random jitter (or near the centroid if orphan); keep existing positions.
6. Reheat proportionally: tiny edit → alpha 0.05–0.1; many additions → 0.3.
7. Patch renderer objects by id.
8. Preserve selection/hover if the node still exists; clear if removed.
9. If the project hands you a full snapshot every time, still diff it. Never recreate all nodes for a one-node change; it resets positions and visual stability.
10. Handle renames/moves: if ids derive from paths, a rename looks like remove+add; allow the host to supply a `renamed(oldId,newId)` hint to carry position over.

Test it (see checklist): add, remove, rename, bulk add 500, link change, then confirm positions of untouched nodes move by less than a small epsilon after settle.

## 5. Filtering and grouping

Pipeline, each stage pure and cacheable (D; the ordering matches one plugin's documented order, A for that plugin):

```
raw graph
 → exclusions (never enter graph / layout)
 → kind toggles (tags, attachments, unresolved)
 → search query
 → orphan filter (decide: orphans computed on the filtered graph)
 → visible set  (feeds layout: hidden nodes should not exert forces)
 → groups (ordered query→color, first match wins)  [presentation only]
 → hover/selection dimming                           [presentation only]
```

- Filter results should be a `Set<id>` plus a version counter. Layout receives a patch (remove/add) instead of seeing "invisible" nodes, otherwise invisible nodes still push others.
- When filtering hides nodes, keep their last positions so un-filtering restores layout instead of re-exploding.
- Query language: begin with substring on label/path, plus `tag:` / `path:` / `file:` and `-term` if the data supports them. Obsidian's help defers to its Search page for operators (A) and community plugins implement subsets (A scoped). Document what you support.
- Group matching cost: precompile queries into predicates; run on node add/change only.
- "Active vs inactive" (D): active = in visible set and not dimmed. Dimmed nodes stay in simulation; filtered nodes do not.

## 6. Camera and viewport

- State: `{cx, cy, k}`; transform `screen = (world − c) × k + viewportCenter`.
- Operations: `zoomAt(screenPoint, factor)`, `panBy(dx, dy)`, `fit(bounds, padding)`, `focus(nodeId)`, `tweenTo(target, ms)`.
- Clamp zoom; add inertia/easing only if it doesn't fight precise interaction.
- Local graph: same camera, different visible set; on root change, `focus(root)`.
- Resize: preserve the center and zoom ratio; don't refit unless the user hasn't interacted.
- Persist camera per view (global vs local), but share node positions between them (A: Graph+ shares coordinates and pins across panes and keeps separate camera/filters per pane).

## 7. Interaction state machine

States: `idle → hovering(node) → pressing(node|bg) → dragging(node) | panning | clicking`.
- `pressing` with movement > threshold (≈4 px) → drag or pan; otherwise on pointer-up → click.
- Dragging a node → layout `pin`, reheat low; pointer-up → `release` (or keep pin on modifier).
- Pointer-down on background → pan; wheel → zoomAt; pinch (touch) → zoom + pan.
- Hover is suppressed during drag/pan.
- Right-click → context menu event only; no state change except selection highlight.
- Keyboard (D): `+`/`-` zoom, arrows pan (Shift = bigger step) (A: matches Obsidian's documented keys); optional Tab/arrow node navigation, Enter open, Esc clear.
- Debounce search input (~100–120 ms; A: Graph+ uses 120 ms) and apply filters off the interaction path.
- Cancel camera tweens on any user input.

## 8. Configuration and state

- One typed `GraphSettings` object with defaults, ranges, and a `resetToDefaults()` (Obsidian has "Restore default settings", A).
- Group settings: display (arrows, textFade, nodeSize, linkThickness), forces (center, repel, linkForce, linkDistance), filters, groups.
- Settings changes apply live; coalesce updates to one per animation frame; debounce persistence (~250 ms) (A: Graph+ does this).
- Persist per view: settings; layout positions and pins separately from settings so "reset layout" is possible without touching settings (A: Graph+ offers reset graph layout data).
- Version the persisted schema and migrate.
- Never store derived caches in persisted settings.

## 9. Adapting to an existing codebase

- **Already d3-force + SVG/Canvas?** Keep it. Add Barnes–Hut tuning (`theta`, `distanceMax`), alpha/drag handling, dirty-flag rendering, then optimize rendering only if measured.
- **Already a library (Cytoscape, vis-network, sigma, react-force-graph)?** Use its extension points (layout options, node/edge reducers, event hooks) before replacing it. Check how it handles incremental updates and whether it can freeze/pin nodes.
- **React/Vue/Svelte**: keep per-frame work out of the framework's reactive state. Store positions in refs/typed arrays; push only low-frequency state (hover id, selection, settings) through reactive channels.
- **Server-rendered or static site**: precompute layout offline (static ticks, A per d3 docs) and render with light interactivity.
- **No existing graph**: choose per `rendering-and-performance.md` section 1, then build in the order below.
- Keep a tiny adapter at the boundary so the rest of the app talks to "GraphView" regardless of internals.

## 10. Implementation order (D)

1. Model + diff utilities + unit tests.
2. Layout engine wrapper with the contract in §2 (use the project's lib if present).
3. Renderer drawing positions (nodes, edges), with camera transform.
4. Camera: zoom/pan/fit.
5. Hover/dim, click/open, context menu hook.
6. Drag/pin with reheating.
7. Filters/groups and settings panel.
8. Labels with fade and culling.
9. Local graph.
10. Performance pass (workers, LOD, spatial index) driven by measurements.
11. Persistence and optional extensions.

Ship each step working; don't wait for all eight layers to be perfect.

## 11. Documented examples to learn from (all scoped, A)

- Node Tree Graph: file layout `graph-view` (ItemView) / `graph-renderer` (PixiJS + simulation) / `physics.ts` / `tree-manager.ts` (LRU cache, metadata-change listener, graph regeneration, search filter) / `parser.ts` (https://community.obsidian.md/plugins/node-tree-graph).
- Nebula Graph: `graph/` (build, color, layout targets), `physics/` (simulation, worker, fallback), `render/` (WebGL2 + shaders), `view/` (camera, labels, motion) (https://community.obsidian.md/plugins/nebula-graph).
- Graph+ (woodamsclark): engine/consumer split; shared positions across panes (https://github.com/woodamsclark/graph-plus).
- Advanced Graph View: worker physics, Pixi v8 edge mesh, persisted `positions.json` (https://github.com/n23eos/advanced_graph_view).

These show structure only; none is Obsidian's built-in graph code, and I read READMEs/architecture sections, not their source files.
