[[Home]] · [[Roadmap]] · Roadmap Agent Context Retention

**Status:** Done | **Priority:** High
**Roadmap:** [[Roadmap]] | **Parent:** [[Roadmap Agent]]

Prevent the Roadmap Agent from forgetting or drifting from the specifics of its instructions (CLAUDE.md) during long sessions.

## Problem

During extended Roadmap Agent sessions, the agent can gradually lose track of specific rules and workflows defined in CLAUDE.md. As the conversation grows and context fills up, earlier instructions get compacted or dropped, leading to:

- Forgetting to assign the user to plans awaiting approval or feedback
- Not setting Status to `Planned` once a plan is complete
- Not listing all actionable, single-repo sub-tasks
- Skipping estimates (Time, Complexity, Dependencies) and score recalculation

## Solution Implemented: Checklist-Driven Workflow (Option B)

Added **Operation Checklists** to the end of CLAUDE.md with explicit step-by-step lists for:

1. **After Creating a New Feature (Intake)** — wiki page, roadmap entry, project board item, estimates, score recalculation
2. **After Completing a Plan** — status update, approval section, sub-tasks with single-repo scope, user assignment, estimates, score recalculation
3. **After User Approves a Plan** — status update, user unassignment, issue conversion, delegation
4. **After Any Project Board Change** — score recalculation, wiki sync

Each checklist uses checkbox format so the agent can mentally track completion of each step.

## Why Checklists

- Checklists survive context compaction better than prose instructions — they're concise and scannable
- The agent can re-read just the checklist section rather than the entire CLAUDE.md
- Each step is explicit and verifiable, reducing reliance on the agent's memory of earlier context

## Other Options Considered

- **A. Periodic re-reading** — useful but doesn't help if the agent doesn't know what to look for
- **C. Shorter sessions** — good practice but doesn't fix the root cause within a session
- **D. Session summaries** — complementary but adds overhead
- **E. Context anchoring** — depends on Claude Code features that may change

## Repos Affected
- `bh679/Chess` (wiki) — CLAUDE.md updated with Operation Checklists section
