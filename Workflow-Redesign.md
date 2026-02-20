[[Home]] · [[Roadmap]] · Workflow Redesign

**Status:** Done | **Priority:** High
**Roadmap:** [[Roadmap]] | **Parent:** —

Redesign the agent workflow to support the user's actual needs: free-flowing idea capture, concurrent execution, plan approval, post-development review, and priority-based visibility.

## Design: Product Engineer

The old Roadmap Agent + Dev Agent split has been replaced by a single **Product Engineer** agent per feature. Each Claude Code Desktop session handles one feature end-to-end: plan → build → test → ship.

### Key Changes

- **Single agent per feature** — no handoff between Roadmap Agent and Dev Agent
- **Claude Code Desktop sessions** — no claude-code-action dependency
- **Plan mode for approval** — agent enters plan mode, user clicks Approve button
- **Git worktrees** — isolated concurrent development per feature
- **Single-port dev server** — chess-api serves both API and client static files via `CLIENT_DIR`
- **Playwright + Claude vision** — automated browser testing with visual analysis
- **GitHub Project board** — fully automated tracking (agent manages all fields)

### Status Lifecycle

Idea → Planned → In Development → Ready for Testing → Testing → Done

### Configuration

- **Project repo:** `bh679/chess-project` — contains CLAUDE.md, settings.json, .gitignore
- **Permissions:** `.claude/settings.json` — pre-approved tool access for new sessions
- **Port tracking:** `./ports/<session-id>.json` — coordination between concurrent sessions

### Documentation

- Product Engineer CLAUDE.md: `bh679/chess-project/CLAUDE.md`
- Wiki editing guide: `bh679/chess-client.wiki/CLAUDE.md`

## User Requirements (met)

1. **Free space for ideas** — start a new session anytime
2. **Approve plans before execution** — plan mode with Approve button
3. **See plans needing approval, organised by priority** — GitHub Project board
4. **Approve work after development and testing before merge** — agent presents results in session, user confirms merge
5. **Track work in progress** — GitHub Project board with automated status updates

## Dependencies

- None — this is a foundational workflow change that other features build on
