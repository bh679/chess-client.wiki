[[Home]] · Roadmap

# Roadmap

> **Status key:** Each feature page has a status on its first line.
> **Idea** → **Planned** (`Approved: No`) → **Approved** (user sets `Approved: Yes`) → **In Development** → **Testing** (deployed to dev site) → **Merge Approved** → **Done**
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
- [ ] [[Roadmap Agent]] — AI agent managing the project roadmap lifecycle
- [ ] [[Dev Agent]] — AI agent implementing features via Claude Code GitHub Action
- [ ] [[Blogging Agent]] — AI agent publishing weekly development blog posts

## DevOps & Marketing
- [ ] [[Blogging Agent]] — weekly blog posts on roadmap development progress
