[[Home]] · [[Roadmap]] · Roadmap Agent Context Retention

**Status:** Planned | **Priority:** High | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** [[Roadmap Agent]]

Prevent the Roadmap Agent from forgetting or drifting from the specifics of its instructions (CLAUDE.md) during long sessions.

## Problem

During extended Roadmap Agent sessions, the agent can gradually lose track of specific rules and workflows defined in CLAUDE.md. As the conversation grows and context fills up, earlier instructions get compacted or dropped, leading to:

- Forgetting to assign the user to plans awaiting approval or feedback
- Not setting Status to `Planned` once a plan is complete
- Not listing all actionable, single-repo sub-tasks
- Skipping estimates (Time, Complexity, Dependencies) and score recalculation

## Workflow

1. Add Operation Checklists section to CLAUDE.md
2. Test that the agent follows checklists during a planning session
3. Iterate on checklist completeness based on observed failures

## Repos Affected
- `bh679/Chess` (wiki) — update CLAUDE.md with Operation Checklists section

## Implementation Approach

Add an **Operation Checklists** section to the end of CLAUDE.md with explicit step-by-step checkbox lists for each key operation. The agent can re-read just this section rather than the entire file.

### Proposed Checklists

**After Creating a New Feature (Intake):**
- [ ] Wiki page created using the template (breadcrumb + metadata + description)
- [ ] Added to `Roadmap.md` in the appropriate section
- [ ] Draft item created on project board with description + wiki link
- [ ] Status set to `Idea` on project board
- [ ] Priority set on project board
- [ ] Initial estimates set: Time Estimate, Complexity, Dependencies
- [ ] Score recalculation triggered
- [ ] Git commit and push wiki changes

**After Completing a Plan:**
- [ ] Wiki page updated: Status → `Planned`, `Approved: No` added to metadata line
- [ ] `## Approval` section added to wiki page
- [ ] Sub-tasks listed with **single-repo scope** (one repo per sub-task)
- [ ] Sub-tasks ordered: backend first, then frontend
- [ ] Each sub-task has: acceptance criteria, testing requirements, dependencies
- [ ] Project board item description updated with plan summary + numbered sub-tasks
- [ ] Project board Status → `Planned`
- [ ] Project board `Approved` → `No`
- [ ] Estimates refined: Time Estimate, Complexity, Dependencies
- [ ] **User assigned** to the project item (signals approval needed)
- [ ] Score recalculation triggered
- [ ] Git commit and push wiki changes

**After User Approves a Plan:**
- [ ] Project board Status → `Approved`
- [ ] Wiki page Status → `Approved`, `Approved: Yes`
- [ ] **User removed** as assignee (no action needed from them)
- [ ] Draft converted to GitHub Issue
- [ ] Sub-issues created and linked to parent (if sub-tasks exist)
- [ ] `claude[bot]` assigned to the first sub-issue (or the issue itself)
- [ ] Score recalculation triggered
- [ ] Git commit and push wiki changes

**After Any Project Board Change:**
- [ ] Score recalculation triggered
- [ ] Wiki page updated if status changed
- [ ] Git commit and push wiki changes

### Why Checklists

- Checklists survive context compaction better than prose — they're concise and scannable
- The agent can re-read just the checklist section rather than the entire CLAUDE.md
- Each step is explicit and verifiable, reducing reliance on memory

### Other Options Considered

- **Periodic re-reading of CLAUDE.md** — useful but doesn't help if the agent doesn't know what to look for
- **Shorter sessions** — good practice but doesn't fix the root cause within a session
- **Session summaries** — complementary but adds overhead
- **Context anchoring** — depends on Claude Code features that may change

## Dependencies
- [[Roadmap Agent]] — this is an improvement to the current agent

## Files Likely Affected

### Chess wiki
- `CLAUDE.md` — add Operation Checklists section at the end

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2025-02-19
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach — checklist-driven workflow in CLAUDE.md
- [ ] Checklist completeness — covers all commonly forgotten steps
- [ ] Files affected
- [ ] Priority is appropriate

### Notes
_The checklists are based on specific failures observed during this session: forgetting user assignment, status updates, sub-task design, and score recalculation._
