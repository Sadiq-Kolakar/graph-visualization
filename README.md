# Graph Visualization Skill

A reusable agent skill for building, improving, debugging, and recreating **Obsidian-inspired, force-directed graph visualizations** in any web technology stack.

> **Disclaimer:** This project is an independent, community-style engineering resource. It is not affiliated with, endorsed by, or sponsored by Obsidian (Dynalist Inc.). Obsidian's built-in Graph View is closed source. This skill relies only on public documentation, public discussions, and public plugin repositories, and it clearly separates confirmed facts from hypotheses and recommendations.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [Usage](#usage)
- [How the Skill Works](#how-the-skill-works)
- [Evidence Classification](#evidence-classification)
- [Design Principles](#design-principles)
- [Research Sources](#research-sources)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Most graph-visualization help is either a one-off demo or a library tutorial. This skill is different: it is a **workflow and reference library** that teaches an AI coding agent how to approach graph work on *any* project.

The agent is guided to inspect the existing project first, identify its renderer and simulation stack, compare current behavior with a documented target experience, make the smallest effective change, tune physics on realistic data, and validate with measurements.

The skill is technology-agnostic. It can recommend D3, PixiJS, Canvas, SVG, WebGL, or Three.js, but it never forces a stack on a project that already has a suitable one.

## Features

| Area | What it covers |
|---|---|
| **Graph behavior** | Notes as nodes, links as edges, in-degree node sizing, hover highlight and dimming, zoom, pan, drag, click, context menu, local graph with depth |
| **Filters and groups** | Search filter, tag, attachment, orphan and existing-only toggles, exclusion patterns, query-based color groups |
| **Visual styling** | Node radius, link thickness, arrowheads, label fade, interaction states (default, hover, selected, neighbor, dimmed) |
| **Physics** | Repulsion (inverse-square, many-body, collision), spring links, centering and gravity, damping, cooling and reheating, drag and pinning |
| **Integration methods** | Euler, semi-implicit Euler, velocity Verlet, with a practical recommendation |
| **Performance** | Barnes–Hut, spatial grids, Web Workers, batched rendering, culling, level of detail, render-on-demand, incremental updates |
| **Architecture** | Eight separated layers: data, physics, rendering, camera, interaction, filtering, state, synchronization |
| **Validation** | Functional, physics, and performance checklists at ~100, ~1,000, and ~5,000 nodes, plus a report template |

## Repository Structure

```text
graph-visualization-skill/
├── SKILL.md
├── README.md
└── references/
    ├── obsidian-graph-behavior.md
    ├── physics-and-simulation.md
    ├── rendering-and-performance.md
    ├── architecture-and-implementation.md
    ├── research-sources.md
    └── validation-checklist.md
```

| File | Purpose |
|---|---|
| `SKILL.md` | Entry point. Trigger description, the 10-step workflow, preservation rules, and guidance on which reference to read |
| `references/obsidian-graph-behavior.md` | Documented Obsidian Graph View behavior and how to reproduce it; essential versus optional features |
| `references/physics-and-simulation.md` | Force models, damping, cooling, drag handling, integrators, performance, tuning recipe, failure diagnosis |
| `references/rendering-and-performance.md` | Renderer decision table, edges, labels, culling, hit testing, workers, incremental updates, scale ladder |
| `references/architecture-and-implementation.md` | Layer responsibilities, data and event contracts, sync, filter pipeline, camera, interaction state machine |
| `references/research-sources.md` | Every source with URL, type, findings, evidence class, and limitations |
| `references/validation-checklist.md` | Test cases, benchmark protocol, and reporting template |

## Installation

Place the `graph-visualization-skill/` folder where your agent loads skills.

| Setup | Location |
|---|---|
| Claude Code (personal) | `~/.claude/skills/graph-visualization-skill/` |
| Claude Code (project) | `<your-project>/.claude/skills/graph-visualization-skill/` |
| Other agents | Point the agent at `graph-visualization-skill/SKILL.md` |

```bash
# Example: personal install for Claude Code
git clone <your-repository-url> graph-visualization-skill
mkdir -p ~/.claude/skills
cp -r graph-visualization-skill ~/.claude/skills/
```

The `description` field in the `SKILL.md` frontmatter is what triggers the skill.

## Usage

Describe the graph work you want in natural language. Examples:

- "Make this graph feel like Obsidian's graph view."
- "My force-directed layout jitters and never settles."
- "Nodes explode when I add new notes."
- "The graph lags at 3,000 nodes. Find out why."
- "Add hover highlighting, color groups, and a local graph."
- "Build an Obsidian-style knowledge graph for my docs site."

You do not need to mention Obsidian for the skill to apply to graph or force-layout tasks.

## How the Skill Works

The agent follows this workflow:

1. Inspect the project structure and any existing graph implementation.
2. Identify the framework, renderer, data model, and simulation library.
3. Determine what the user actually wants changed.
4. Compare existing behavior against the requested graph experience.
5. Identify missing or broken features.
6. Design a minimal implementation plan.
7. Implement without unnecessarily rewriting working code.
8. Tune physics using real graph data.
9. Test interactions, stability, responsiveness, and performance.
10. Summarize the changes and remaining limitations.

The agent must not replace a working graph implementation simply because another library might be preferable.

## Evidence Classification

Every important finding in the reference files carries one of these labels:

| Label | Meaning |
|---|---|
| **A: Confirmed** | Documented by Obsidian, or stated by a reliable source (scoped to that source) |
| **B: Historical** | Public developer statement about a past implementation |
| **C: Community hypothesis** | Plausible technical explanation, unverified against the current implementation |
| **D: Engineering recommendation** | Recommendation based on research, performance, and software engineering principles |

Categories B, C, and D are never presented as confirmed Obsidian internals.

## Design Principles

- **Inspect before changing.** Never assume the stack.
- **Preserve working code.** Adapt and extend rather than rewrite.
- **Separate concerns.** Physics must not be coupled to the renderer; exchange positions as plain arrays and events.
- **Tune on real data.** There are no universal physics constants.
- **No idle work.** A settled graph does no simulation and no redraw work until something changes.
- **Incremental updates.** Patch data by diff; never rebuild everything for a small change.
- **Measure, don't assume.** Performance claims require measurements.

## Research Sources

Full details, findings, and limitations are in [`references/research-sources.md`](references/research-sources.md). Primary sources include:

- [Obsidian Help: Graph view](https://obsidian.md/help/plugins/graph)
- [Obsidian Forum: Understanding the Graph View core](https://forum.obsidian.md/t/understanding-the-graph-view-core/41020)
- [Obsidian Forum: Graph view, physics, and force directed graphs](https://forum.obsidian.md/t/graph-view-physics-and-force-directed-graphs/72586)
- [Node Tree Graph](https://community.obsidian.md/plugins/node-tree-graph)
- [Nebula Graph](https://community.obsidian.md/plugins/nebula-graph)
- [Graph+ (community listing)](https://community.obsidian.md/plugins/graph-plus)
- [Advanced Graph View](https://github.com/n23eos/advanced_graph_view)
- [d3-force documentation](https://d3js.org/d3-force/simulation)
- [PixiJS v8 performance tips](https://pixijs.com/8.x/guides/concepts/performance-tips)

## Known Limitations

- Obsidian's internal graph implementation is not public. Only the official help page is confirmed behavior; the Pixi.js renderer and the force equations are historical or hypothetical evidence.
- Plugin findings come from documentation and README-level pages. Plugin source files were not read line by line.
- Two of the starting repositories (`NicolasOng/graph-plus` and `zhengyuan-public/obsidian-node-tree-graph`) could not be fetched directly during research. Evidence came from a fork page and the community plugin page respectively. Note also that the Obsidian community listing named "graph-plus" belongs to a different author than `NicolasOng/graph-plus`.
- Performance thresholds and default values are starting points to verify on your own hardware and data.
- Plugin-reported performance figures are unverified claims.
- The skill has not been run through an automated evaluation loop.

## Contributing

Contributions are welcome. Useful areas:

- Reading plugin source files (`physics`, renderer, settings modules) to upgrade README-level findings to source-level evidence.
- Adding measured benchmark results with hardware details.
- Adding framework-specific adapters or notes (React, Vue, Svelte, and others).

Guidelines:

1. Label every factual claim with an evidence class (A, B, C, or D) and cite a source.
2. Do not present hypotheses or recommendations as confirmed Obsidian internals.
3. Keep `SKILL.md` focused and practical; put detail in `references/`.
4. Do not claim access to private or confidential source code.

## License

[License](License.md)
