# Rendering and Performance

Labels: **A** confirmed (library docs or a plugin's own README, scoped to that source) · **B/C** about Obsidian internals · **D** recommendation.

**Obsidian status:** a forum replier says Pixi.js does the rendering and D3 was replaced for performance (B, weak: unnamed, undated, second-hand; https://forum.obsidian.md/t/understanding-the-graph-view-core/41020). Treat as a hint. Nothing else about its renderer is confirmed.

## Contents
1. Choosing a renderer (decision table)
2. Rendering nodes and edges efficiently
3. Labels
4. Culling and level of detail
5. Hit testing and hover
6. Camera and redraw policy
7. Workers, offscreen, GPU
8. Incremental updates
9. Measuring
10. Scale ladder

---

## 1. Choosing a renderer

**First inspect the project (D).** Keep the existing renderer unless measurement shows it is the bottleneck. Changing renderer is the most expensive change you can make.

| Option | Good up to (rough, D; measure) | Pros | Cons | Pick when |
|---|---|---|---|---|
| SVG | a few hundred nodes | DOM events, CSS styling, accessibility, crisp text | Layout/paint cost grows fast; animation of thousands of elements is slow | small graphs, embedded docs, need DOM interactivity |
| Canvas 2D | ~1–3k nodes comfortably | Simple, no dependencies, good control | CPU-bound; manual hit testing; full redraw per frame | medium graphs, existing Canvas code |
| WebGL via a 2D engine (PixiJS, regl, sigma.js, deck.gl) | 5k–50k+ | Batching, GPU, sprites, shaders | More complexity; text is the hard part; context-loss handling | large graphs, smooth zoom/pan required |
| Three.js / WebGL 3D | varies | 3D, glow effects | Needs 3D interaction design; labels harder | user wants 3D |
| WebGPU | frontier | Compute shaders for layout | Support/maturity varies | only with a strong reason |

Evidence that these tiers are used in practice (A for each plugin, scoped): Node Tree Graph uses PixiJS v8 on WebGL; Nebula Graph uses a WebGL2 renderer drawing "every note and link in a handful of draw calls"; Advanced Graph View uses Pixi.js v8 with edges as one GPU line-list mesh and claims 10,000+ nodes at 50+ FPS (unverified, no method published); a Graph+ fork has a Canvas 2D view plus WebGL 3D. Tier thresholds above are D, not benchmarked here.

## 2. Nodes and edges

- **Nodes**: pre-render a circle texture once and draw as sprites tinted per node (D). PixiJS docs: small Graphics are about as fast as Sprites, but hundreds of complex Graphics can be slow, so use sprites there (A, https://pixijs.com/8.x/guides/concepts/performance-tips).
- **Edges**: draw all edges as one batched geometry (one `Graphics`/mesh/line-list), not one object per edge. Update vertex positions in place instead of rebuilding geometry (A as practiced by Advanced Graph View).
- **Dimming** by writing alpha per instance, not by creating new objects (D).
- **Arrowheads**: expensive. Draw only when zoomed in enough that they are legible, and only for visible edges (D).
- **Edge thickness**: hairline at low zoom; thicker only when zoomed in (D). Thousands of semi-transparent overlapping lines look like fog; lower alpha with density (D).
- **Colors**: read from theme tokens once; avoid per-frame style resolution (D).
- **Pixel ratio**: cap `devicePixelRatio` (e.g. 2) on large canvases to bound fill cost (D).

## 3. Labels

Labels are the hardest part visually and in cost.

- Use a text approach that batches: bitmap font/SDF atlas or pre-rendered text textures. PixiJS docs suggest cheaper text strategies for dynamic content (a third-party skill summary mentions BitmapText; treat as a lead, check current docs).
- **Fade by zoom** (Obsidian has a "text fade threshold" slider, A as a control; its mapping is undocumented): alpha = smoothstep(threshold − w, threshold + w, zoom) (D).
- **Importance-based reveal**: at low zoom show labels only for high-degree nodes, hovered node and its neighbors, selected node (D).
- **Collision-aware labeling**: skip a label if its box overlaps an already-placed higher-priority label. Compute in screen space, only on camera/zoom change or settle, not every tick (D).
- **Cap visible labels** (e.g. 200–500) so they cannot overwhelm the graph (D).
- Keep text size in screen pixels, constant under zoom, with a max.
- Draw text with a halo/outline for contrast against edges (D).

## 4. Culling and level of detail

- **Viewport culling**: skip objects outside the view. In PixiJS v8 culling is opt-in and "if you are GPU-bound it will improve performance; if you are CPU-bound it will degrade performance" (A, performance tips). In a graph, CPU is often the bottleneck (many objects), so test both.
- A practitioner report found culling helps zoomed-in views but not the zoomed-out full-graph view, and used **level-of-detail by zoom** for the latter (A as report, https://medium.com/neo4j/scale-up-your-d3-graph-visualisation-part-2-2726a57301ec).
- LOD plan (D):
  - Zoomed far out: points/tiny circles, no labels, no arrows, hairline edges (optionally only edges incident to hubs or the strongest N).
  - Mid: circles, labels for important nodes.
  - Zoomed in: full detail, arrows, all labels that fit.
- Enforce a **minimum on-screen node size** (one plugin floors at 2.5 px, A for it) so nodes never vanish.

## 5. Hit testing and hover

- Canvas/WebGL have no DOM per node. Use a spatial index (grid or quadtree) rebuilt when positions change materially; d3's `simulation.find(x, y, radius)` does this (A: exists in the API, https://d3js.org/d3-force/simulation).
- Convert pointer → world coordinates through the inverse camera transform before lookups.
- Throttle hover work to one lookup per animation frame, not per mouse event (D).
- Hit radius = max(visual radius, ~6–8 px) so small nodes are targetable (D).
- Compute neighbor sets from adjacency maps in O(degree), not by scanning all edges (D).
- If the project uses PixiJS interactive objects, avoid enabling events on thousands of children; use the spatial index instead (D).

## 6. Camera and redraw policy

- Camera = `{x, y, k}` (center and zoom). All drawing goes through one world→screen transform.
- Zoom anchored to the cursor: keep the world point under the pointer fixed (D).
- Clamp zoom to a sensible range. Apply easing to keyboard zoom and "fit/focus" (D).
- **Render on demand**: redraw only when positions, camera, or visual state changed (dirty flag). Nebula Graph documents zero idle frames after settling and tests for it (A for that plugin). Default to this (D).
- Decouple rates: simulation ticks and rendering need not match. Render at display rate; tick at most once or twice per frame; throttle motion to 30 FPS if power matters (A for Nebula's 30 FPS motion redraw).
- Pause everything on `visibilitychange` hidden / window blur (A: Nebula pauses on focus loss).
- Auto-fit the camera after first settle, but cancel auto-fit on any manual pan/zoom (A: Advanced Graph View does this).

## 7. Workers, offscreen, GPU

- **Simulation in a Web Worker** so UI never blocks. Documented approach in d3 docs for static layouts of large graphs (A) and used by Nebula Graph and Advanced Graph View (A scoped). Protocol (D): main → worker: `init(nodes, links, config)`, `patch(add/remove/update)`, `setConfig`, `pin(id, x, y)`, `release(id)`, `reheat(alpha)`, `stop`. Worker → main: `positions(Float32Array transferable)`, `settled`. Use transferable buffers and reuse them (ping-pong two buffers) to avoid allocation.
- **OffscreenCanvas** to render in a worker: possible, but input handling and text complicate it. Only after profiling shows main-thread rendering is the bottleneck (D).
- **GPU layout**: heavy investment; consider at 50k+ nodes (D).
- Bundlers: inline workers (Blob) if the host cannot serve extra files (A: Advanced Graph View inlines its worker).

## 8. Incremental updates

Never rebuild everything for a small change (D):
- Keep `Map<id, Node>` and adjacency maps. On data change compute a diff: added / removed / changed nodes and edges.
- Patch the simulation: add nodes near neighbors, remove nodes and incident edges, update link arrays (d3 requires re-calling `links()` after the link array changes, A), reheat with small alpha.
- Patch renderer objects by id; pool/reuse sprites for removed nodes.
- Debounce bursts (vault sync, file watchers): coalesce changes per frame or ~100–250 ms (A: Graph+ batches updates per animation frame and debounces saves by 250 ms, scoped).
- Cache derived values (in-degree, radii, group colors) and invalidate selectively.
- Persist settled positions so reopening is instant and stable (A: Nebula and Advanced Graph View persist layout; scoped).

## 9. Measuring

Measure, don't guess. See `validation-checklist.md` for the full protocol. Quick tools:
- `performance.now()` around tick and around render; keep rolling p50/p95 over 120 frames.
- Browser Performance panel for long tasks; `PerformanceObserver({type:'longtask'})`.
- FPS via `requestAnimationFrame` deltas; also record frame-time p95 (spikes matter more than mean).
- `performance.memory` (Chromium only) or heap snapshots for leaks after repeated open/close and filter toggles.
- Count draw calls and object counts from the renderer.

## 10. Scale ladder (D, verify per project)

| Nodes | Typical approach |
|---|---|
| ≤ 300 | Anything works; SVG fine. Prioritize look and interactions. |
| 300–2,000 | Canvas or WebGL; Barnes–Hut; single batched edge draw; label culling. |
| 2,000–10,000 | WebGL; worker simulation; LOD; spatial index; on-demand rendering. |
| 10,000+ | Worker + typed arrays + LOD + edge sampling at low zoom; consider precomputed/persisted layout; consider GPU layout beyond ~50k. |

Plugin claims in this range (10k+ at 50+ FPS) are unverified; benchmark on your own hardware and target devices, including a low-end laptop.
