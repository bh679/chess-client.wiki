[[Home]] · Roadmap

# Roadmap

> **Status key:** Each feature page has a status on its first line.
> **Idea** → **Planned** (Approved field empty) → **Approved** (user sets `Approved: Yes`) → **In Development** → **Ready for Testing** (deployed to dev site) → **Testing** (user actively testing) → **Merge Approved** → **Done**
> Only features with `Approved: Yes` can be picked up for implementation.

## Core Gameplay
- [x] [[Local-First Game Persistence]] — save to localStorage first, sync to server in background
- [ ] [[User Account System]] — persistent player identity, stats, and game history
- [ ] [[Premoves]] — queue moves before your turn

## Multiplayer & Social
- [ ] [[Online Multiplayer]] — real-time online play between two human players via WebSockets
- [ ] [[Live Spectating]] — "Live" tab in game browser, watch games in real-time
- [ ] [[Chess Meets Omegle]] — video-call-enabled chess with random matchmaking

## Analysis
- [ ] [[Board Analysis]] — core analysis engine for evaluating positions and moves
- [ ] [[Evaluation Bar]] — live favor score bar like chess.com
- [ ] [[Post-Game Summary]] — classify moves as brilliant/great/best/book/good/inaccuracy/mistake/blunder

## UX
- [ ] [[Game Review Filters]] — filter game history by completion status, winner, player type, and more
- [ ] [[Analysis Review]] — post-game analysis display and review UI
- [ ] [[Arrow Tools]] — draw arrows and highlight squares on the board
- [ ] [[Review on main board]] — replay games directly on the main board instead of a modal

## AI Engines
- [ ] [[AI Engine Selection]] — add engine selector with Torch 4 support
- [ ] [[Stockfish Version Display]] — show engine name/version in AI selection

## Automation & Agents
- [ ] [[Workflow Redesign]] — redesign agent workflow for idea capture, concurrent execution, and review
- [ ] [[Roadmap Agent]] — AI agent managing the project roadmap lifecycle
- [ ] [[Dev Agent]] — AI agent implementing features via Claude Code GitHub Action
- [ ] [[Blogging Agent]] — AI agent publishing weekly development blog posts
- [ ] [[Async Roadmap Agent]] — autonomous version monitoring GitHub Issues and wiki edits

## Tooling & Infrastructure
- [x] [[Allowlist Wiki Writes]] — pre-authorise file writes to eliminate permission prompts
- [ ] [[Update READMEs with Wiki Links]] — add Documentation sections linking to wikis
- [ ] [[Approval Workflow Improvement]] — streamline the approval process via project board fields
- [x] [[Single Source CLAUDE.md]] — one canonical CLAUDE.md, chess-api references it
- [x] [[Breadcrumb Page Name]] — breadcrumbs include current page name (unlinked)
- [x] [[Roadmap Agent Context Retention]] — operation checklists to prevent forgetting steps
- [x] [[Wiki Feature Audit]] — ensure all features have wiki pages before linking
- [ ] [[Automated Browser Testing]] — Playwright-based headless testing in CI
