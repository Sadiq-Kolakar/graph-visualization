# Research Sources

Evidence classes: **A** confirmed · **B** historical dev statement · **C** community hypothesis · **D** our engineering recommendation.
Research date: 2026-11-29. Pages change; re-check before quoting versions or numbers.

## Contents
1. Obsidian official
2. Obsidian forum (internals evidence)
3. Plugin implementations
4. Library documentation
5. Rendering engineering
6. Discrepancies and access limits
7. What remains unknown

---

## 1. Obsidian official

### Graph view – Obsidian Help
- URL: https://obsidian.md/help/plugins/graph (also https://obsidian.md/help/Plugins/Graph+view)
- Type: official documentation
- Findings (all **A**): core plugin; circles = notes, lines = internal links; nodes grow as more notes link to them; hover highlights connections; click opens note; right-click context menu; zoom via scroll or `+`/`-`; pan via drag or arrow keys (Shift speeds up); filters: Search files, Tags, Attachments, Existing files only, Orphans; Excluded files patterns hide files; Groups = search query + color; Display: Arrows, Text fade threshold, Node size, Link thickness, Animate (time-lapse by creation time); Forces: Center force ("how compact", higher = more circular), Repel force, Link force ("rubber band" tightness), Link distance; Local graph via "Open local graph" with a Depth slider, supports global settings.
- Limitations: describes controls, never the equations, integrator, or renderer. Does not list search operators (defers to the Search page). "Higher center force = more circular" is documented, but the formula is not.

## 2. Obsidian forum (internals evidence)

### "Understanding the Graph View core"
- URL: https://forum.obsidian.md/t/understanding-the-graph-view-core/41020
- Type: forum thread
- Findings (**B**, weak): a replier states Pixi.js does the rendering, "everything else is custom", and that it used to be D3 but was not performant enough. Also relays (second-hand, via Discord) that exposing a graph API would be messy.
- Limitations: speaker is unnamed and not identified as a developer; undated; second-hand. Treat as the best available hint, not confirmation. Consistent with plugin authors' public remarks (e.g. volglass issue #24: "I heard that Obsidian uses PixiJS", https://www.github.com/turtton/volglass/issues/24, hearsay).

### "Graph view, physics, and force directed graphs"
- URL: https://forum.obsidian.md/t/graph-view-physics-and-force-directed-graphs/72586
- Type: forum thread (Choquet, Dec 6 2023)
- Findings (**C**): hypothesizes four forces: spring `(d − linkDistance) × linkForce`; Coulomb-like `−repel / d²`; center `min(d(center,x) − centerForce, 0)`; a mouse drag force. Follow-up says link and repulsion resemble d3-force's link and many-body forces ("good chance" inverse-square) while the center force did not line up with d3 position forces. A relayed Discord remark says Obsidian once used d3 then moved to Pixi, so the current force code is unknown.
- Limitations: author states it is not verified against Obsidian. Do not present these formulas as Obsidian internals.

### Slider behavior reports
- URLs: https://forum.obsidian.md/t/local-graph-shows-incorrectly-when-the-forces-are-set-to-be-0-0/13261 ; https://forum.obsidian.md/t/graph-view-settings-to-move-node-clusters-into-better-positions/17809
- Type: user reports
- Findings (**C**, observational): setting all forces to exactly 0 can misplace local-graph nodes (workaround: ~0.02); zeroing center force before adjusting the others helps spread clusters.
- Limitations: single-user anecdotes on old versions.

## 3. Plugin implementations (none is Obsidian's built-in code)

### Node Tree Graph (zhengyuan-public)
- URL: https://community.obsidian.md/plugins/node-tree-graph (repo: https://github.com/zhengyuan-public/obsidian-node-tree-graph)
- Type: community plugin page with README/architecture
- Findings (**A** for this plugin only): PixiJS v8 WebGL renderer; `physics.ts` with semi-implicit Euler, many-body repulsion, spring attraction, centering, tree separation multiplier, simulated annealing via alpha decay; parser → tree-manager (LRU cache, listens to vault metadata changes, regenerates graph on demand) → renderer; visibility order: orphan/file filters, then tag/attachment toggles, then hover dimming; hover highlights neighbors up/down/both to a depth; search filter implements Obsidian-style operators at file level only.
- Limitations: author says defaults are still being tuned and 1,000+ note vaults are untested; progressive viewport loading "untuned". Direct repo fetch was blocked in this session; findings come from the community page's rendered architecture section.

### Nebula Graph
- URL: https://community.obsidian.md/plugins/nebula-graph
- Type: community plugin page
- Findings (**A** for this plugin): WebGL2 renderer drawing notes and links in "a handful of draw calls"; force simulation in a Web Worker with main-thread fallback; layout modes Force / Clustered / Radial; Louvain community detection; forces: repulsion, link distance, gravity, folder clustering; after settling "does no work at all until something changes"; motion redraws capped at 30 FPS and paused when unfocused; cursor-anchored zoom, drag to pin, Alt-click unpin; persists last settled layout (`layout.json`) and pins; claims a 2,600-note layout "in a second or two".
- Limitations: integrator and spatial acceleration (Barnes–Hut?) not stated; no frame-rate/hardware data; label rendering technique not described. Note: several unrelated plugins are also called "Nebula" (e.g. github.com/7evyr/obsidian-nebula, Three.js 3D); confirm you mean this one.

### Graph+ (NicolasOng/graph-plus lineage)
- URLs: https://github.com/NicolasOng/graph-plus (direct fetch blocked in session); fork https://github.com/rodeengel/graph-plus
- Type: GitHub repository (via fork page)
- Findings (**A**, fork README): custom force-directed graph; Canvas 2D view and WebGL 3D view; forces exposed: charge, centering, link strength, collision, link distance; experimental per-link-type directional forces (`up`, `down`, `left`, `right`, `distance:Nx`); typed links from frontmatter and Dataview-style inline fields; node-group queries use Obsidian-like syntax (`path:`, `file:`, `tag:`, `-`); saved settings "profiles".
- Limitations: could not read `src/` or `ARCHITECTURE.md`; physics algorithm and 3D library not stated. I could not verify what differs between the fork and upstream.

### Graph+ (woodamsclark/graph-plus) — different project, same name
- URLs: https://community.obsidian.md/plugins/graph-plus ; https://github.com/woodamsclark/graph-plus
- Type: community listing + README
- Findings (**A**): engine/consumer separation (`graph-engine`: consumer owns data and persistence; engine owns layout, rendering, camera, hit testing, gestures, filters); shared node coordinates and pins across panes while each pane keeps its own camera, filters, focus; defaults: repulsion 1000, link strength 1, link distance 250, center 0.1, velocity decay 0.4, collision spacing 60; slider updates batched per animation frame; saves debounced 250 ms; search debounced 120 ms.
- Limitations: renderer technology and integrator not stated; no benchmarks. Its defaults are in its own units, not transferable to other engines.

### Advanced Graph View (n23eos)
- URL: https://github.com/n23eos/advanced_graph_view
- Type: community plugin README
- Findings (**A** for this plugin): d3-force in a Web Worker (UI thread never computes physics); Pixi.js v8 on WebGL; edges as a single GPU line-list mesh with position updates written into a vertex buffer; auto-fit camera after settle, cancelled by manual pan/zoom; node screen-size floor of 2.5 px; positions persisted; claims 10,000+ nodes at 50+ FPS.
- Limitations: README gives no benchmark method or hardware; treat the figure as unverified. LOD/culling not described.

### Other plugins glimpsed in search (not studied deeply)
Extended Graph, Juggl, 3D Graph (AlexW00 / HananoshikaYomaru, built on 3d-force-graph), Speed Graph (layout in background, d3-force model reimplemented in Rust/WASM per its page). Useful for ideas only.

## 4. Library documentation

All **A** for the library; none describe Obsidian.

- d3-force simulation: https://d3js.org/d3-force/simulation — velocity Verlet integrator, Δt = 1, unit mass; tick = update alpha, apply forces, velocity decay, integrate, apply `fx/fy`; defaults alpha 1, alphaMin 0.001, alphaDecay ≈ 0.0228 (≈300 ticks), alphaTarget 0, velocityDecay 0.4; reheating via `alphaTarget` + `restart()`; drag pattern pins with `fx/fy`.
- d3-force many-body: https://d3js.org/d3-force/many-body — strength default −30; theta default 0.9 (Barnes–Hut); distanceMin 1; distanceMax ∞; O(n log n) per application; global across disconnected components.
- d3-force link: https://d3js.org/d3-force/link — distance default 30; strength default `1 / min(count(source), count(target))`; iterations default 1; no "rest length" term (distance plays that role).
- d3-force position (x/y/radial): https://d3js.org/d3-force/position — strength default 0.1; adds `(target − pos) × strength` to velocity. (`forceCenter` page not retrieved; it translates positions rather than adding velocity, from general knowledge: treat as **unverified here**.)
- d3-force collide: https://d3js.org/d3-force/collide — radius default 1, strength default 1, iterations default 1; soft constraint by default.
- Limitation: link-force "bias" internals are in source, not docs; not retrieved.

## 5. Rendering engineering

- PixiJS v8 performance tips: https://pixijs.com/8.x/guides/concepts/performance-tips — culling is off by default; helps if GPU-bound, can hurt if CPU-bound; small Graphics are about as fast as Sprites, hundreds of complex Graphics can be slow (**A**).
- PixiJS culler plugin: https://pixijs.com/8.x/guides/components/application/culler-plugin — opt-in, `cullable`, `cullArea` (**A**).
- Neo4j dev blog (Jan Zak, 2020): https://medium.com/neo4j/scale-up-your-d3-graph-visualisation-part-2-2726a57301ec — web-worker layout, Pixi rendering, culling helps zoomed-in views but not full-graph views; level-of-detail by zoom for full views (**A** as a report of one author's experience).
- Rendering Fast Graphics with PixiJS: https://medium.com/@bigtimebuddy/rendering-fast-graphics-with-pixijs-6f547895c08c — batching considerations for many Graphics (**A**, vendor-adjacent blog).
- Observable example (D3 + Pixi): https://observablehq.com/@dianaow/force-directed-graph-webgl-canvas-with-pixi-js (not read in depth).

## 6. Discrepancies and access limits

- The user's starting URL `NicolasOng/graph-plus` could not be fetched directly (not on the session's allowlist). Evidence for that lineage comes from a fork page. The Obsidian community listing named "graph-plus" belongs to a different author (woodamsclark). Do not merge their findings.
- The user's starting URL `zhengyuan-public/obsidian-node-tree-graph` repo page was also blocked; the community plugin page's architecture section was used instead.
- No plugin source files (`renderer`, `physics`) were read line-by-line. Findings are README/architecture-section level. If deeper evidence matters, clone the repos in an environment with network access and read `physics.ts`, the renderer, and the settings modules.

## 7. What remains unknown about Obsidian's built-in graph

- Current renderer (Pixi/WebGL is B/C-level evidence only) and whether it uses a worker.
- Exact force equations, integrator, spatial acceleration, damping, cooling schedule.
- How slider values map to internal constants; why zero values misbehave.
- Label placement/culling method; hit-testing method.
- Whether node radius is linear or sub-linear in incoming-link count (only "more references → bigger" is confirmed).
- Initial placement strategy.
