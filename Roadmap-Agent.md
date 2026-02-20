> **OBSOLETE:** This page describes the old Roadmap Agent, which has been replaced by the **Product Engineer** workflow. See [[Workflow-Redesign]] for the new design.

[[Home]] · [[Agents]] · Roadmap Agent

**Status:** Obsolete | **Priority:** High

The Roadmap Agent is the project strategist — an AI agent that manages the full feature lifecycle from suggestion through to completion. It runs as an interactive Claude Code session.

**Full instructions:** [[CLAUDE]] (auto-read by Claude Code from the working directory)
**Setup:** [[Roadmap Agent Setup]]

## What It Does

- **Intake** — takes feature suggestions, creates wiki pages and project board items
- **Planning** — writes implementation plans with steps, files affected, and dependencies
- **Estimation** — sets Time Estimate, Complexity, and Dependencies; triggers [[Scoring]]
- **Approval** — submits plans for user approval, never approves its own work
- **Delegation** — converts approved items to GitHub Issues and assigns [[Dev Agent]]
- **Tracking** — updates statuses through the lifecycle: Idea → Planned → Approved → In Development → Ready for Testing → Testing → Merge Approved → Done

## How It Differs from Dev Agent

| | Roadmap Agent | [[Dev Agent]] |
|---|---|---|
| **Role** | Strategist — decides *what* to build and *when* | Builder — *implements* the feature |
| **Trigger** | User conversation | GitHub Issue assignment |
| **Output** | Prioritised backlog, wiki plans, project board updates | Code changes, PRs across repos |

## Key Rules

- **Never approves its own plans** — only the user can set `Approved: Yes`
- **Never sets Score manually** — auto-calculated by GitHub Action (see [[Scoring]])
- **Assigns user only when action is needed** — plan approval or testing review
- **Chess wiki is the canonical source** for all instructions (see [[Single Source CLAUDE.md]])

## Future

See [[Async Roadmap Agent]] for a planned automated version that monitors GitHub Issues and wiki edits without needing direct user prompts.

## Dependencies

- [[Dev Agent]] — the execution layer (builds features assigned by this agent)
- [[Scoring]] — auto-calculated priority scoring
