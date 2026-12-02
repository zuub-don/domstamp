---
title: Chaos laboratory
description: Reproduce, minimize, and reason about seeded browser-state fault campaigns.
---

Chaos testing is deterministic. A campaign is generated from a seed, then replayed as an explicit operation list.

## Run a campaign

```bash
CHAOS_SEED=3737844653 CHAOS_STEPS=100 npm run test:chaos
```

The default laboratory combines browser-state faults such as:

- branch hiding, reordering, cloning, and replacement;
- form value, selection, and focus changes;
- nested scrolling;
- slot assignment and text changes in an open Shadow DOM root;
- frame detachment, reattachment, and navigation;
- bounded live-region churn;
- network success, delay, 503, disconnect, and truncated bodies.

## Failure record

Every failing campaign records:

- seed and step count;
- exact generated plan;
- browser project;
- checkpoint hashes, when both the first run and the replay complete;
- replay command;
- Playwright trace and screenshot;
- minimized failing history when reduction succeeds.

This record converts “the browser was chaotic” into a reproducible test case.

## Minimization

The reducer removes ranges of operations and replays the candidate plan. It keeps a smaller plan only when a single campaign over the candidate still fails a checkpoint invariant.

Every checkpoint asserts:

- every document reports a `stable` consistency status;
- all frame parents resolve;
- node IDs are unique and all node parents and references remain closed;
- traversal stays within the configured node and depth budgets;
- the same plan and initial state produce the same semantic checkpoint hashes on replay.

## Operational use

Keep the exact seed in regression tests after fixing a defect. Add a smaller hand-authored conformance case when the minimized history reveals a stable browser primitive worth testing directly.
