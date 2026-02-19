[[Home]] · [[Roadmap]] · Workflow Redesign

**Status:** Idea | **Priority:** High
**Roadmap:** [[Roadmap]] | **Parent:** —

Redesign the agent workflow to support the user's actual needs: free-flowing idea capture, concurrent execution, plan approval, post-development review, and priority-based visibility.

## User Requirements

1. **Free space for ideas** — always available to submit ideas for later implementation. Idea capture triggers planning but does not consume resources needed for submitting more ideas.
2. **Approve plans before execution** — review implementation plans before any code is written.
3. **See plans needing approval, organised by priority** — a single view of all plans awaiting approval, sorted by score/priority.
4. **Approve work after development and testing before merge** — review the built feature, test it, and approve before it goes to main.
5. **Track work in progress** — a space to see all ideas in various stages, ensuring the right things are being prioritised.

## Current Pain Points

- The Dev Agent (claude-code-action) cannot test — it pushes code it can't verify
- Feedback loop is slow: comment → workflow triggers → agent runs → pushes → user pulls and tests
- Single Claude Code Desktop session for dev means no concurrency
- The Roadmap Agent session is also the only place to submit ideas — if it's busy planning, idea capture is blocked

## Design Questions (to resolve before planning)

- Should the Dev Agent be Claude Code Desktop (tight build→test loop) or claude-code-action (async concurrency) or both?
- How should the user be notified when plans need approval? (GitHub notifications? Project board view? Both?)
- How should the user be notified when work is ready for review?
- Should the Roadmap Agent run as an always-on session or be started on demand?
- What does "approve work before merge" look like? (PR review? Issue comment? Project board field?)

## Dependencies

- None — this is a foundational workflow change that other features will build on
