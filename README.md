# graph-visualization-skill

A reusable skill for building, improving, debugging, or recreating **Obsidian-inspired force-directed graph views** in any web stack.

## Layout

```
graph-visualization-skill/
├── SKILL.md                                  # trigger + workflow (read first)
├── README.md                                 # this note
└── references/
    ├── obsidian-graph-behavior.md            # what Obsidian documents; how to reproduce it
    ├── physics-and-simulation.md             # forces, damping, drag, integrators, tuning, diagnosis
    ├── rendering-and-performance.md          # renderer choice, labels, culling, workers, scale ladder
    ├── architecture-and-implementation.md    # layers, contracts, sync, filters, camera, interaction
    ├── research-sources.md                   # sources, findings, evidence classes, limitations
    └── validation-checklist.md               # functional / physics / performance tests, report template
```

## Install / use

- As a skill: place the folder where your agent loads skills (for example `~/.claude/skills/graph-visualization-skill/` or a project's `.claude/skills/`), or package it for upload.
- Without installing: tell the agent to read `graph-visualization-skill/SKILL.md` and follow it.
- Invoke by describing the work: "make this graph feel like Obsidian's", "my force layout jitters", "graph lags at 3k nodes", "add hover highlighting and a local graph".

## Evidence discipline

Obsidian's graph is closed source. Every claim is labeled A (confirmed), B (historical developer statement), C (community hypothesis), or D (our recommendation). See `references/research-sources.md` for sources, limitations, and what is still unknown.
"# graph-visualization" 
