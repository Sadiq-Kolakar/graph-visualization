# Physics and Force Simulation

Evidence labels: **A** confirmed fact (here mostly about d3-force docs, not Obsidian) · **C** community hypothesis about Obsidian · **D** engineering recommendation.

**Obsidian status in one line:** the help page documents four sliders (center, repel, link force, link distance) and nothing else (A). Obsidian's equations are unknown; a forum hypothesis exists (C). Everything below is a model that *behaves like* those sliders, not a description of Obsidian internals.

## Contents
1. Mental model and the simulation loop
2. Repulsion
3. Link attraction
4. Centering and gravity
5. Damping, cooling, stability
6. Dragging and pinning
7. Integration methods
8. Performance of force calculation
9. Mapping Obsidian-style sliders (D)
10. Tuning recipe
11. Failure diagnosis table
12. Reference implementation sketch

---

## 1. Mental model and the loop

Each node has position `p`, velocity `v`, unit mass. Each tick: add up forces → update velocities → apply friction → move nodes → pin fixed nodes. A global `alpha` ("temperature") scales force strength and decays toward a target so the layout cools and stops.

d3-force's tick (A, https://d3js.org/d3-force/simulation): `alpha += (alphaTarget − alpha) × alphaDecay`; apply forces with new alpha; `v *= (1 − velocityDecay)`; `p += v`; reset pinned nodes (`fx/fy`, zero velocity). Defaults: alpha 1, alphaMin 0.001, alphaDecay ≈ 0.0228 (≈300 ticks to stop), alphaTarget 0, velocityDecay 0.4. The integrator is described as velocity Verlet with Δt = 1 and unit mass.

Why this structure is a good template (D): forces are independent, composable, and individually removable; cooling is one scalar; stopping is automatic.

## 2. Repulsion

Prevents overlap and gives the graph breathing room.

### Models
| Model | Formula (force magnitude on a node from another at distance d) | Cost | Notes |
|---|---|---|---|
| Inverse-square (Coulomb-like) | `F = k / d²` | O(n²) naive, O(n log n) with Barnes–Hut | Very strong at short range; needs a minimum distance clamp. Forum hypothesis for Obsidian (C). |
| d3 many-body | direction × `strength × alpha / d²`-style with `distanceMin`, `distanceMax`; strength default −30 (negative repels) | O(n log n) via quadtree, `theta` 0.9 default (A, https://d3js.org/d3-force/many-body) | Global: affects disconnected components too. |
| Inverse-linear (`1/d`) | `F = k / d` | same | Longer-range, gentler near field; spreads big graphs more evenly. |
| Collision (min-distance) | Separate overlapping circles so `d ≥ r_a + r_b` | grid/quadtree based | Soft by default in d3 (strength 1, iterations 1; A). Not a layout force, a readability guarantee. |

### Trade-offs (D)
- Use many-body for global structure and collision for guaranteed non-overlap. They are complementary.
- Pure `1/d²` with no clamp explodes when two nodes start at nearly the same point. Clamp `d ≥ distanceMin` and jitter exactly coincident nodes (d3 uses random direction, A).
- Without `distanceMax`, far clusters still push each other; a finite cutoff gives more local layouts and large speedups at 1k+ nodes (A per d3 docs: finite distanceMax "improves performance and produces a more localized layout").
- Scale repulsion with node size if big hubs should claim more room: `strength_i = −k × (1 + r_i/r0)`.

## 3. Link attraction (springs)

Hooke-style: `F = stiffness × (d − restLength)` along the line between linked nodes.

- d3 calls rest length `distance` (default 30) and stiffness `strength` (default `1/min(deg(source), deg(target))`) (A, https://d3js.org/d3-force/link). The degree-based default weakens links on hubs, which improves stability (A).
- Too short rest length → clumps that repulsion fights, causing jitter. Too long → loose strings, components drift apart, hairball.
- Stiffness too high relative to repulsion → oscillation; too low → graph looks random.
- Edge-specific distance (D): `restLength = base × f(edgeKind)` or by endpoint size: `r_a + r_b + padding`, so linked hubs don't overlap.
- `iterations > 1` makes links stiffer for lattices at higher cost (A).
- Obsidian: "link force" and "link distance" are two sliders (A); the forum notes users confuse them (C). Interpretation (D): force = stiffness, distance = rest length.

## 4. Centering and gravity

Without it, disconnected components and orphans fly apart because repulsion is global.

| Option | Behavior | Notes |
|---|---|---|
| Translate-to-centroid (`forceCenter`-style) | Shifts all nodes so the centroid sits at the center | Doesn't pull outliers in; just stops whole-graph drift. Not verified in this research (the d3 center page wasn't retrieved); treat as general knowledge. |
| Per-node pull (`forceX/forceY`-style) | Adds `(target − pos) × strength` to velocity (A; default 0.1) | Pulls orphans and stray components in. Obsidian's "higher center force → more circular graph" (A) matches the visual effect of a per-node pull. Whether Obsidian does this is unknown. |
| Gravity proportional to distance from center, weighted by degree (D) | Orphans (degree 0) pulled more strongly | Keeps isolated nodes on screen without squashing the main structure. |
| Group/cluster centers (D, optional) | Pull each node toward its group's anchor | Use for folder/tag clustering; anchors themselves repel each other. |

Prefer weak per-node pull (0.01–0.1 in d3 units) plus centroid translation. Too strong → everything collapses into a disc and repulsion/collision fight constantly.

## 5. Damping, cooling, stability

- **Velocity damping**: `v *= (1 − velocityDecay)`. d3 default 0.4. Lower values may converge to better layouts but risk oscillation (A). Raise toward 0.5–0.6 if nodes oscillate (D).
- **Velocity cap** (D): clamp |v| per tick to e.g. a few node-radii. Prevents one bad tick from launching a node across the canvas.
- **Alpha decay / cooling**: higher decay settles faster but can freeze in a poor local minimum; lower is slower but usually better (A). d3 ties the stop to `alphaMin`.
- **Stop when settled**: stop the timer at `alpha < alphaMin` (A). Also stop the *render* loop; redraw only when something changes (D; one plugin documents "zero idle frames" as a tested behavior, A for that plugin).
- **Reheating**: after data changes or interaction, set `alpha` (e.g. 0.3) and restart. Use a smaller bump for small edits, larger for structural changes (D).
- **Warm start**: when a node is added, spawn it near a connected neighbor (with small jitter), not at the origin. This is the single biggest cause of "explosion on update" fixes (D).
- **Deterministic seeds** (D): d3 places NaN-position nodes in a phyllotaxis spiral (A). Seed random jitter for reproducible tests.

## 6. Dragging and pinning

Goal: the dragged node follows the pointer exactly; neighbors respond naturally; the rest stays calm.

Pattern (d3 docs' idiom, A as a documented pattern):
1. pointer-down on node → `alphaTarget(0.3).restart()` (if not already active); set `fx, fy` to the node position.
2. pointer-move → update `fx, fy` to the pointer's *world* position (invert camera transform).
3. pointer-up → `alphaTarget(0)`; release with `fx = fy = null` (or keep them to make a persistent pin).

D refinements:
- Use a modest drag alpha (0.1–0.3). High values make the entire graph thrash.
- Apply a movement threshold before starting a drag so clicks aren't drags.
- Damp the effect on distant nodes by using `distanceMax` on repulsion.
- Pinned nodes are excluded from integration but still exert forces.
- Offer persistent pins (Alt-click to unpin is one plugin's convention, A for that plugin).

## 7. Integration methods

| Method | Update | Pros | Cons |
|---|---|---|---|
| Explicit Euler | `p += v·dt; v += a·dt` | Simplest | Gains energy; unstable at larger steps. |
| Semi-implicit (symplectic) Euler | `v += a·dt; p += v·dt` | Same cost, far more stable; one plugin uses it (A for that plugin: Node Tree Graph) | First-order accurate. |
| Velocity Verlet | `p += v·dt + ½a·dt²; recompute a; v += ½(a_old+a_new)dt` | Second-order, good energy behavior | Needs force evaluation twice per step unless caching; with heavy damping the accuracy benefit is mostly invisible. |
| d3-force style | Forces add to v, damping, then `p += v`, Δt = 1 | Proven, cheap | Described as velocity Verlet in the docs (A) but effectively semi-implicit with damping. |

**Recommendation (D):** semi-implicit Euler with fixed Δt = 1 in "tick units", velocity damping, velocity cap, and alpha scaling. For a damped, cooled, interactive layout, accuracy is irrelevant; stability and cost matter. Use a fixed step per tick, not wall-clock dt, to keep layouts reproducible; run multiple ticks per frame if the frame budget allows.

## 8. Performance of force calculation

- Naive pairwise repulsion is O(n²): 1k nodes ≈ 500k pair evaluations/tick; 5k ≈ 12.5M.
- **Barnes–Hut** (quadtree, treat distant cells as one body when `cell_width / distance < theta`): O(n log n) (A, d3 docs). theta default 0.9; raising it speeds up at the cost of accuracy (D; a third-party guide suggests ~1.5 for faster/coarser).
- **distanceMax cutoff** gives large savings at 1k+ nodes (A).
- **Spatial grid** for collision and short-range repulsion: O(n) with uniform density; simpler than a quadtree if node sizes are similar (D).
- **Links** are O(m); rarely the bottleneck.
- **Web Worker**: move the simulation off the main thread; send positions as a transferable `Float32Array` per tick/frame. Documented in practice by plugins (Nebula Graph, Advanced Graph View; A for those plugins) and recommended by d3 for static layouts of large graphs (A).
- **Run fewer ticks on large graphs**: lower alphaDecay cost by pre-warming N ticks synchronously (in a worker) before first paint (D).
- **GPU force simulation** is possible but a heavy investment; consider only past ~50k nodes (D).
- **Idle**: stop the timer when settled; resume on interaction (A/D as above).

## 9. Mapping Obsidian-style sliders (D)

Obsidian exposes four sliders. If the product wants the same UX, expose four user-level controls and map them to internal constants. Mapping is yours to design; Obsidian's is unknown.

| UI control | Internal mapping (suggested) |
|---|---|
| Center force (0–1) | per-node pull strength ≈ `0.002 + 0.1 × c²` (non-linear; slider feel is better at low end) |
| Repel force (0–20ish) | many-body strength ≈ `−base × repel` with `base` scaled to typical node radius |
| Link force (0–1) | link stiffness multiplier |
| Link distance (30–500) | link rest length (px, world units) |

Guard against exact zeros: set minimum values (e.g. 0.01) or treat 0 explicitly as "force removed". A forum report shows an Obsidian local graph misbehaving with all three forces at 0 (C), a reminder that divide-by-zero or degenerate normalization lurks there.

## 10. Tuning recipe (use real data)

1. Load the real graph (or synthetic with the same degree distribution: some hubs, long tail, orphans, 2+ components).
2. Start from library defaults. Disable everything except repulsion + links + weak centering.
3. Pick `linkDistance` ≈ 1.5–3× typical node diameter at default zoom.
4. Raise repulsion until nodes of degree-1 rarely overlap; then add collision with `radius = r + 1..2 px`.
5. Raise link stiffness until clusters are visibly tight but not oscillating.
6. Add centering just enough that orphans and small components stay on screen.
7. Set damping so a drag-and-release settles in about 1–2 s without visible ringing.
8. Check: (a) 10 s idle → no movement and no CPU use; (b) drag a hub → neighbors follow, far nodes barely move; (c) add 20 nodes → no explosion; (d) delete a hub → graph relaxes without jumping.
9. Re-run at 100 / 1,000 / 5,000 nodes. Constants that work at 100 nodes usually need re-scaling: repulsion and link distance grow with √n or with desired layout radius (D). Make them functions of n, or expose "density" as one user control.
10. Save tuned defaults with the data profile they were tuned on. Never present them as universal.

## 11. Failure diagnosis

| Symptom | Likely causes | Fixes |
|---|---|---|
| Endless jitter | velocity decay too low; alpha never decays (alphaTarget ≥ alphaMin); stiffness too high vs repulsion; collision iterations fighting link force | raise damping; ensure alphaTarget = 0 after interaction; lower link strength; lower collision strength |
| Nodes explode on start/update | coincident nodes with 1/d² and no min distance; new nodes at origin; huge alpha reheat | `distanceMin`, jitter, spawn near neighbor, smaller reheat, velocity cap |
| Graph drifts off-screen | no centering; asymmetrical forces; momentum carried by pinned-node release | centroid translation + weak pull; zero velocities on release |
| Components fly apart | global repulsion + no per-node centering | per-node pull stronger for orphans; or cap repulsion with distanceMax |
| Hairball | link distance small, repulsion weak, hubs with many links at full strength | degree-scaled link strength (d3 default does this), larger repulsion on hubs, hide low-value edges |
| Dragging moves the whole graph | high drag alpha; strong links; no distanceMax | lower drag alpha; reduce stiffness; add distanceMax |
| Won't settle | alphaMin too low; decay too slow; oscillation | raise alphaMin/decay; raise damping; cap velocity |
| Looks rigid/static | too much damping, too-fast cooling | lower decay; keep a small residual alpha only while interacting |
| NaN positions | divide by zero distance; invalid input positions | clamp distances; validate inputs; d3 initializes NaN to phyllotaxis (A) |

## 12. Reference implementation sketch (language-agnostic, D)

```text
state: x[], y[], vx[], vy[]  (typed arrays), fixed[] (bool), alpha, alphaTarget, alphaDecay, velocityDecay
tick():
  alpha += (alphaTarget - alpha) * alphaDecay
  ax[], ay[] = 0
  repulsion(quadtree over x,y; theta; distanceMin; distanceMax; strength) -> ax, ay   // scaled by alpha
  springs(links; restLength; stiffness) -> ax, ay                                       // scaled by alpha
  centering(x,y; strength) -> ax, ay
  collision(grid; radius) -> positional correction (separate pass)
  for i: if !fixed[i]: vx[i] = clamp((vx[i] + ax[i]) * (1 - velocityDecay), vmax)
         else vx[i] = 0
  for i: if !fixed[i]: x[i] += vx[i]   // semi-implicit Euler, dt = 1
  emit positions (transfer Float32Array when in a worker)
  if alpha < alphaMin and alphaTarget == 0: stop timer; emit 'settled'
```

If the project already uses d3-force, do **not** reimplement this: configure `forceManyBody`, `forceLink`, `forceX/Y`, `forceCollide`, and wire drag as in section 6.
