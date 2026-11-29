# Validation Checklist

Use after implementing or changing a graph. Record results (numbers, not "looks fine"). Thresholds are **D** starting points; adjust to the product and target devices and state your adjustments.

## Contents
1. Test data
2. Functional tests
3. Physics tests
4. Performance tests and protocol
5. Regression and preservation
6. Reporting template

---

## 1. Test data

Prepare at least:
- **Small** ≈100 nodes, **Medium** ≈1,000, **Large** ≈5,000 (only if the target environment supports it; otherwise state the largest tested).
- Realistic shape: power-law-ish degrees (a few hubs, long tail), 5–15% orphans, 2–5 disconnected components, a few cycles, some self-links and duplicate links, long labels, unicode labels.
- Seeded generator so runs are reproducible. Also test with the user's real data if available.
- Edge cases: empty graph, 1 node, 2 nodes, 1 edge, all orphans, one giant star, two hubs sharing leaves, 10k edges on 1k nodes.

## 2. Functional tests

| # | Check | Pass criteria |
|---|---|---|
| F1 | Nodes and edges render | Count rendered == count in model (after filters); no missing/duplicate objects |
| F2 | Node size reflects in-degree | Higher in-degree → larger radius; capped; orphan nodes still visible |
| F3 | Zoom: wheel, `+`/`-` | Cursor-anchored for wheel; clamps at min/max; no jump |
| F4 | Pan: drag, arrow keys, Shift+arrows | Smooth; Shift moves faster |
| F5 | Drag node | Node follows pointer; releases cleanly; click-without-move does not drag |
| F6 | Click opens; right-click menu | Fires exactly once; menu event includes node and screen point |
| F7 | Hover highlight/dim | Neighbors and incident edges emphasized; others dimmed; clears on leave; no flicker at edges of nodes |
| F8 | Selection state | Distinct visual; survives pan/zoom; cleared if node removed |
| F9 | Search filter | Matching nodes visible; non-matching removed from layout; clearing restores previous positions |
| F10 | Tags / attachments / existing-only / orphans toggles | Each toggles only its category; combined toggles compose correctly |
| F11 | Color groups | Query → color; first match wins; unmatched default; order change updates immediately |
| F12 | Display controls | Arrows, text fade, node size, link thickness apply live; reset to defaults works |
| F13 | Local graph | Depth 1..n shows expected BFS rings; re-roots on active-node change; keeps positions of retained nodes |
| F14 | Keyboard | Documented keys work; focus visible; Esc clears |
| F15 | Updates don't corrupt state | After add/remove/rename/bulk-add, ids unique, edges reference existing nodes, hover/selection valid, no orphaned renderer objects |
| F16 | Resize and DPR change | No distortion; center preserved |
| F17 | Teardown | Closing the view stops timers/workers/listeners; reopening works; no console errors |
| F18 | Empty/degenerate data | No exceptions; sensible empty state |

## 3. Physics tests

Automate where possible (headless: run N ticks with a seeded layout, then assert).

| # | Check | Pass criteria (starting points) |
|---|---|---|
| P1 | No excessive overlap | After settle, fraction of node pairs with distance < r_a + r_b is < 1% (excluding intentionally merged nodes) |
| P2 | Linked nodes stay close | Median edge length within 0.5–2× configured link distance; no edge > 10× |
| P3 | No uncontrolled drift | Centroid and bounding box stay within the viewport-scale bounds over 60 s; orphans remain within 3× the main cluster's radius |
| P4 | Settles | Max node speed < ε (e.g. 0.01 px/tick) within a time limit (e.g. ≤ 10 s for 1k nodes) and the sim timer stops |
| P5 | No idle work | After settling, 10 s idle: 0 sim ticks, 0 render frames (or at most event-driven), CPU ≈ 0 |
| P6 | Drag stability | Dragging a hub: nodes beyond 3 hops move < small fraction of the drag distance; after release, settles within ~2 s with no ringing |
| P7 | Reheat on update | After adding 20 nodes, new nodes land near neighbors, existing nodes move < threshold, and the sim stops again |
| P8 | No NaN/Infinity | Positions finite for every tick incl. coincident starting positions and zero-valued sliders |
| P9 | Slider extremes | Each force at min and max: no explosion, no freeze, no NaN; documented behavior at 0 |
| P10 | Determinism | Same seed + data → same layout within tolerance |
| P11 | Component separation | Disconnected components don't overlap and don't leave the viewport |
| P12 | Filter round-trip | Hide then restore 50% of nodes: layout returns near original, not re-exploded |

## 4. Performance tests

### Protocol
1. Use a production build, not dev mode. Close other tabs. Note hardware, browser, OS, DPR, and screen size.
2. Warm up 5 s. For each scenario record ≥ 10 s.
3. Capture: FPS (mean and **p95 frame time**), simulation tick time (mean, p95), time to first settled layout, time to first paint, interaction latency (pointer event → visual change), long-task count (> 50 ms), JS heap before/after.
4. Repeat each size at 100 / 1,000 / 5,000 nodes (state which were not run and why).
5. Measure at three zoom levels (far, mid, near) and with labels on/off.

### Scenarios
| # | Scenario | Starting targets (D) |
|---|---|---|
| R1 | Idle after settle | 0 ticks, no frames or event-driven only |
| R2 | Pan/zoom continuous | ≥ 55 FPS at 100 and 1k; ≥ 30 FPS at 5k on target hardware; no frame > 100 ms |
| R3 | Drag a node | Pointer-to-draw latency < ~50 ms; ≥ 30 FPS at 1k |
| R4 | Hover sweep | < 4 ms of hover work per frame at 1k |
| R5 | Initial layout | 100: < 1 s; 1k: < 5 s to usable; 5k: first paint < 2 s, settle in background/worker |
| R6 | Filter keystroke | Result visible < 200 ms at 1k |
| R7 | Bulk update (+500 nodes) | UI stays responsive; no frame > 100 ms (worker or chunked) |
| R8 | Memory | No growth over 20 open/close cycles; no growth over 100 filter toggles |
| R9 | Worker (if used) | Main-thread tick cost ≈ 0; transfer cost per frame measured |
| R10 | Low-end device | Repeat R2/R3 on a slow laptop or with 4× CPU throttle |

Publish the measured table. If a target is missed, state the measured number and the plan (e.g. LOD, worker, lower theta accuracy, edge sampling). Plugin-reported figures (e.g. 10k+ nodes at 50+ FPS) are unverified claims from README text; never cite them as your own results.

## 5. Regression and preservation

- Existing tests pass before and after.
- Public API, events, config keys, saved layouts and URLs unchanged (or migrated).
- Visual diff of default state on a fixed seed before/after for unrelated screens.
- Features that existed before still exist (feature inventory from workflow step 4).
- No new dependencies unless justified in the report.
- Accessibility sanity: keyboard path to open a node, visible focus, sufficient contrast, reduced-motion respected (skip tweens and time-lapse).

## 6. Reporting template

```
Summary of changes: ...
Stack kept / changed (and why, with numbers): ...
Gaps closed vs. gaps remaining (table from workflow step 4): ...
Functional: F1–F18 pass/fail/not applicable
Physics: P1–P12 with measured values
Performance: hardware + table for 100 / 1k / 5k (or note not run)
Evidence labels: which claims about Obsidian are A / B / C; which behaviors are D choices
Known limitations / next steps: ...
```
