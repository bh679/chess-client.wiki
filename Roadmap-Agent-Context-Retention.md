[[Home]] · [[Roadmap]] · Roadmap Agent Context Retention

**Status:** Idea | **Priority:** High
**Roadmap:** [[Roadmap]] | **Parent:** [[Roadmap Agent]]

Prevent the Roadmap Agent from forgetting or drifting from the specifics of its instructions (CLAUDE.md) during long sessions.

## Problem

During extended Roadmap Agent sessions, the agent can gradually lose track of specific rules and workflows defined in CLAUDE.md. As the conversation grows and context fills up, earlier instructions get compacted or dropped, leading to:

- Forgetting template formats (breadcrumbs, metadata lines, approval sections)
- Skipping steps in the workflow (e.g. not triggering score recalculation, not assigning the user)
- Drifting from naming conventions or file structures
- Re-inventing processes that are already defined in CLAUDE.md

## Possible Solutions

### A. Periodic re-reading of CLAUDE.md
The agent re-reads CLAUDE.md at regular intervals during long sessions to refresh its understanding of the rules. Could be triggered by a reminder in the instructions themselves.

### B. Checklist-driven workflow
For key operations (intake, planning, delegation), CLAUDE.md includes explicit checklists that the agent must work through step-by-step, reducing reliance on memory.

### C. Shorter, focused sessions
Instead of one long session covering many tasks, break work into shorter focused sessions (one feature at a time). Each session starts fresh with CLAUDE.md fully loaded.

### D. Session summaries
At compaction/context boundaries, the agent writes a structured summary of what's been done and what's pending, including key rules to carry forward.

### E. Tooling — context anchoring
Use Claude Code's `/compact` with a custom prompt that preserves CLAUDE.md rules in the compacted context. Or use a pinned system prompt that survives compaction.

## Dependencies
- [[Roadmap Agent]] — this is an improvement to the current agent

## Repos Affected
- `bh679/Chess` (wiki) — may update CLAUDE.md with checklists or re-read instructions
