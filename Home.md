# Chess — Roadmap

> **Status key:** Each feature page has a status on its first line.
> **Idea** → **Planned** (`Approved: No`) → **Approved** (user sets `Approved: Yes`) → **In Development** → **Testing** (deployed to dev site) → **Done**
> Only features with `Approved: Yes` can be picked up for implementation.

## Automation & Agents
- [ ] [[Roadmap Agent]] — AI system to manage, prioritize, and orchestrate feature implementation
- [ ] [[Feature Agent]] — AI agent that implements approved features in dev branches via Claude Code CLI
- [ ] [[Issue-Triggered Claude CLI]] — GitHub Action triggers Claude CLI on new issues to auto-implement in a dev branch
- [[Dev Agent Prompts]] — standard rules for all dev agents: versioning (V.MM.PPPP), commit messages, README updates

## Core Gameplay
- [ ] [[Local-First Game Persistence]] — save to localStorage first, sync to server in background
- [ ] [[User Account System]] — persistent player identity, stats, and game history
- [ ] [[Premoves]] — queue moves before your turn

## Multiplayer & Social
- [ ] [[Online Multiplayer]] — real-time online play between two human players via WebSockets
- [ ] [[Live Spectating]] — "Live" tab in game browser, watch games in real-time
- [ ] [[Chess Meets Omegle]] — video-call-enabled chess with random matchmaking

## Analysis & UX
- [ ] [[Game Review Filters]] — filter game history by completion status, winner, player type, and more
- [ ] [[Evaluation Bar]] — live favor score bar like chess.com
- [ ] [[Post-Game Summary]] — classify moves as brilliant/great/best/book/good/inaccuracy/mistake/blunder
- [ ] [[Analysis and Review]] — post-game analysis tools
- [ ] [[Arrow Tools]] — draw arrows and highlight squares on the board

## AI Engines
- [ ] [[AI Engine Selection]] — add engine selector with Torch 4 support
- [ ] [[Stockfish Version Display]] — show engine name/version in AI selection
