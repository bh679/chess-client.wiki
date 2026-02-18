[[Home]] · [[Roadmap]] · Approval Workflow Improvement

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Improve the approval workflow so the Roadmap Agent can reliably detect when a user has approved a feature plan, without requiring manual wiki edits.

## Problem

The current approval workflow requires the user to:
1. Edit the wiki page markdown and change `Approved: No` → `Approved: Yes`
2. Or set the `Approved` field on the GitHub Project board

This is clunky — editing raw markdown to change an approval field is error-prone and unintuitive. The Roadmap Agent also cannot easily detect when approval happens on the project board because project field changes don't trigger webhook events that the agent can listen to.

## Workflow

1. Decide on the primary approval mechanism (project board vs wiki vs both)
2. Implement the chosen approach
3. Update CLAUDE.md instructions to match
4. Test the full approval → delegation flow

## Repos Affected
- `bh679/Chess` (wiki) — update CLAUDE.md and wiki templates
- No code changes needed in client or server repos

## Implementation Approach

### Option A: Project Board Only (Recommended)

Make the GitHub Project board's `Approved` field the **sole approval mechanism**. Remove the wiki-based `Approved: No/Yes` metadata line.

**How it works:**
1. Roadmap Agent writes plan, sets project board `Approved: No`
2. User reviews the wiki plan page
3. User sets `Approved: Yes` on the **project board** (via GitHub Projects UI)
4. Roadmap Agent checks the project board field via `gh project item-list`
5. When detected, Roadmap Agent updates wiki status to `Approved` and proceeds with delegation

**Pros:**
- Single source of truth for approval (project board)
- No markdown editing required from the user
- The project board UI has a clean dropdown for single-select fields
- Easy for the Roadmap Agent to query programmatically

**Cons:**
- User needs to navigate to the project board to approve
- Approval is decoupled from the plan page (user reads wiki, approves on board)

### Option B: Conversational Approval

The user approves directly in conversation with the Roadmap Agent.

**How it works:**
1. Roadmap Agent presents the plan and asks "Do you approve this plan?"
2. User says "Yes" (or "Approved" or similar)
3. Roadmap Agent sets `Approved: Yes` on the project board and updates the wiki

**Pros:**
- Most natural workflow — the user is already in conversation
- No need to navigate to project board or edit wiki
- Immediate response loop

**Cons:**
- Only works during active Roadmap Agent sessions
- No audit trail outside the conversation
- The CLAUDE.md rule "NEVER set Approved: Yes" would need to be changed to "only set Approved: Yes when the user explicitly approves in conversation"

### Option C: Keep Both (Current Approach, Improved)

Keep both wiki and project board approval, but make the project board the primary trigger.

**How it works:**
- Same as current, but the Roadmap Agent periodically checks `gh project item-list` for items where `Approved: Yes` but Status is still `Planned`
- Wiki approval section becomes informational only (the user can still edit it, but the project board is what the agent checks)

## Recommendation: Option A

Project board as the sole approval mechanism is the cleanest approach. It eliminates the wiki editing friction while keeping a clear, queryable approval state.

If the user wants conversational approval in the future (Option B), it can be layered on top — the Roadmap Agent sets the project board field when the user says "approved" in conversation.

## Dependencies
- [[Roadmap Agent]] — the approval workflow is a core Roadmap Agent responsibility

## Files Likely Affected

### Chess wiki
- `CLAUDE.md` — update approval workflow section, remove wiki-based approval instructions
- Wiki page templates — simplify or remove `Approved: No/Yes` from metadata line
- All existing planned wiki pages — remove `Approved:` from status line (or keep as display-only)

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2025-02-19
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach — Option A (project board only)
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] All dependency pages exist (or are flagged as missing)
- [ ] Priority is appropriate
- [ ] Conversational approval (Option B) is acceptable as a future addition

### Notes
_This change affects how the user interacts with the approval process. Currently the user edits wiki pages — after this change they would use the GitHub Projects board UI. Consider whether the user prefers one over the other._
