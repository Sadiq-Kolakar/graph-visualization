---
name: graph-visualization-skill
description: Build, improve, debug, or recreate Obsidian-style interactive graph views (force-directed node-link graphs with zoom/pan/drag, hover highlighting, filters, color groups, local graphs, physics tuning). Use whenever the user mentions graph view, force-directed layout, node-link diagram, knowledge graph UI, "like Obsidian's graph", d3-force, PixiJS/WebGL/Canvas graph rendering, jittery or exploding nodes, graph performance, or wants any network/relationship visualization to feel fluid, even if they never say "Obsidian".
---

# Graph Visualization Skill (Obsidian-inspired)

Help an agent build or improve a force-directed graph UI that feels like Obsidian's Graph View, **inside whatever project it is working in**. This skill is a workflow plus reference library, not a template to paste in. The main failure modes it prevents: rewriting a working graph because another library "would be nicer", coupling physics to the renderer, tuning forces on toy data, and presenting guesses about Obsidian internals as fact.

## Evidence labels (use them in everything you write)

Obsidian's graph is closed source. Tag claims so the user can tell what is solid:

- **A – Confirmed**: documented by Obsidian or directly observable.
- **B – Historical**: public developer statements about past implementations.
- **C – Community hypothesis**: plausible, unverified against current internals.
- **D – Engineering recommendation**: our advice, not a claim about Obsidian.

Never state B, C, or D as "how Obsidian works". Details and sources: `references/research-sources.md`.

## Workflow (follow in order; do not skip step 1)

1. **Inspect the project.** Read package manifest, framework, existing graph code. Search for: `d3-force`, `d3`, `pixi`, `three`, `sigma`, `cytoscape`, `vis-network`, `react-force-graph`, `<canvas`, `<svg`, `forceSimulation`, `requestAnimationFrame`, `Worker`. Note data shapes (node/edge types), update paths, and test setup.
2. **Identify the stack**: framework, renderer (SVG / Canvas / WebGL), simulation (library or custom), where physics runs (main thread / worker), how state is held.
3. **Clarify the real request.** Is it "add feature X", "fix jitter", "make it faster", or "build from scratch"? If building from scratch with no stack constraints, pick per `references/rendering-and-performance.md` (decision table) and say why. Ask the user only when a wrong guess is expensive.
4. **Gap analysis.** Compare current behavior with `references/obsidian-graph-behavior.md`. Produce a short table: feature → exists / partial / missing / broken. Mark essential vs optional.
5. **Minimal plan.** Smallest change set that closes the gaps. Prefer extending existing code. Replace a renderer or simulator only if it is the measured bottleneck, and say so with numbers.
6. **Implement** following the layering in `references/architecture-and-implementation.md`. Keep physics independent of the renderer; communicate through plain position arrays and events.
7. **Tune on real data** (the user's actual graph, or a realistic synthetic one with hubs, orphans, and disconnected clusters). See `references/physics-and-simulation.md` tuning section. No universal constants exist.
8. **Validate** with `references/validation-checklist.md`: functional, physics, performance at ~100 / ~1,000 / ~5,000 nodes. Measure, don't assume.
9. **Report**: what changed, what was measured, remaining limitations, and which claims are A/B/C/D.

## Preserve existing functionality

- Do not delete or rewrite working modules to fit this skill's structure. Wrap or adapt.
- Keep public props, events, config keys, saved layouts, and URLs stable unless the user asks.
- Make behavior changes switchable (config flag) when a user could reasonably prefer the old behavior.
- Run the project's existing tests before and after; add tests next to existing ones.

## Core behaviors to deliver (essentials vs extensions)

Essential (Obsidian-confirmed, category A): nodes = notes, edges = links, node size grows with incoming references; hover highlights connections; click opens; right-click context menu; wheel/`+`/`-` zoom; drag and arrow-key pan; filters (search, tags, attachments, existing-only, orphans); color groups from queries; display controls (arrows, text fade, node size, link thickness); forces sliders (center, repel, link force, link distance); local graph with depth.

Optional extensions: time-lapse animation, persistent pinned positions, 2.5D/3D, community clustering, node previews, minimap. Offer them; do not add them unasked.

## Physics in one paragraph

Combine: many-body repulsion (Barnes–Hut), spring link attraction, weak centering, velocity damping, and an alpha-style cooling schedule that stops the timer when settled. Dragging pins one node and holds the simulation at a low target alpha; release lets it cool. Semi-implicit Euler or d3-style velocity Verlet at fixed Δt is plenty. Idle graphs must do zero physics and zero redraw work. Full derivations, defaults from d3-force (A-grade facts about d3, not Obsidian), failure diagnoses, and tuning recipe: `references/physics-and-simulation.md`.

## Which reference to read when

| Situation | Read |
|---|---|
| Need to know what Obsidian actually does, or what to copy | `references/obsidian-graph-behavior.md` |
| Writing or tuning forces, fixing jitter/drift/explosion | `references/physics-and-simulation.md` |
| Choosing renderer, culling, labels, workers, 1k–10k+ nodes | `references/rendering-and-performance.md` |
| Structuring modules, data sync, filters, camera, interaction | `references/architecture-and-implementation.md` |
| Citing a source, or judging how trustworthy a claim is | `references/research-sources.md` |
| Finishing work, writing tests, benchmarking | `references/validation-checklist.md` |

Read only what the task needs; each file has a table of contents.

## Hard rules

- Do not claim access to Obsidian's source. All Obsidian internals beyond the official help page are B/C.
- Do not prescribe a library before inspecting the project (step 1).
- Do not tune physics against a 10-node demo.
- Do not leave a simulation or render loop running when nothing is changing.
- Do not rebuild the whole node/edge dataset for a one-note change; diff and patch (see architecture reference).

## Usage note

Invoke by asking for graph work in natural language ("make this graph feel like Obsidian's", "fix the jittery force layout", "my graph lags at 3k nodes"). Point the agent at this folder (`graph-visualization-skill/`) or install it as a skill; the `description` above is the trigger.
