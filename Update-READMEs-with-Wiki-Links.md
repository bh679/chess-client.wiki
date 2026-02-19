[[Home]] · [[Roadmap]] · Update READMEs with Wiki Links

**Status:** Approved | **Priority:** Medium | **Approved:** Yes
**Roadmap:** [[Roadmap]] | **Parent:** —

Add wiki links to both repo READMEs — inline on feature headings and individual bullet points, plus a compact Documentation section for cross-cutting links.

## Workflow

1. Add inline wiki links to feature headings and individual bullet points in the Chess client README
2. Replace the outdated Roadmap link (currently points to TODO.md)
3. Add a compact Documentation section for cross-cutting links (Project Board, Agents, wiki home)
4. Add inline wiki links and a Documentation section to the chess-api server README
5. Commit and push both repos

## Repos Affected
- `bh679/Chess` — update README.md with inline links + Documentation section
- `bh679/chess-api` — update README.md with inline links + Documentation section

## Implementation Approach

### Chess (client) README

#### 1. Inline wiki links on headings and bullet points

Link each feature section heading to the Features index, and each bullet point to its specific feature page:

**Core Gameplay:**
- Heading → `### [Core Gameplay](https://github.com/bh679/Chess/wiki/Features)`
- Full chess rules → [Feature: Game Rules Engine](https://github.com/bh679/Chess/wiki/Feature:-Game-Rules-Engine)
- Chess960 → [Feature: Chess960](https://github.com/bh679/Chess/wiki/Feature:-Chess960)
- Click and drag-to-move → [Feature: Chess Board](https://github.com/bh679/Chess/wiki/Feature:-Chess-Board)
- Legal move highlighting → [Feature: Chess Board](https://github.com/bh679/Chess/wiki/Feature:-Chess-Board)
- Pawn promotion modal → [Feature: Piece Promotion](https://github.com/bh679/Chess/wiki/Feature:-Piece-Promotion)
- Last move highlighting → [Feature: Move Animations](https://github.com/bh679/Chess/wiki/Feature:-Move-Animations)

**AI Opponents:**
- Heading → `### [AI Opponents](https://github.com/bh679/Chess/wiki/Feature:-AI-Opponents)`
- Stockfish WASM engine → [Feature: AI Opponents](https://github.com/bh679/Chess/wiki/Feature:-AI-Opponents)
- Independent AI per side → same page
- ELO-based difficulty → same page
- AI vs AI mode → [Feature: AI vs AI](https://github.com/bh679/Chess/wiki/Feature:-AI-vs-AI)
- Deferred start → [Feature: AI Opponents](https://github.com/bh679/Chess/wiki/Feature:-AI-Opponents)

**Interactive Player Bars:**
- Heading → `### [Interactive Player Bars](https://github.com/bh679/Chess/wiki/Feature:-Player-Configuration)`
- All bullets → [Feature: Player Configuration](https://github.com/bh679/Chess/wiki/Feature:-Player-Configuration)

**Timers:**
- Heading → `### [Timers](https://github.com/bh679/Chess/wiki/Feature:-Time-Controls)`
- All bullets → [Feature: Time Controls](https://github.com/bh679/Chess/wiki/Feature:-Time-Controls)

**Art Styles:**
- Heading → `### [Art Styles](https://github.com/bh679/Chess/wiki/Feature:-Art-Styles)`
- All bullets → [Feature: Art Styles](https://github.com/bh679/Chess/wiki/Feature:-Art-Styles)

**Animations:**
- Heading → `### [Animations](https://github.com/bh679/Chess/wiki/Feature:-Combat-Animations)`
- Move animations → [Feature: Move Animations](https://github.com/bh679/Chess/wiki/Feature:-Move-Animations)
- Combat animations → [Feature: Combat Animations](https://github.com/bh679/Chess/wiki/Feature:-Combat-Animations)
- Enhanced combat effects → same page
- Animation toggle → [Feature: Combat Animations](https://github.com/bh679/Chess/wiki/Feature:-Combat-Animations)

**Game Database & History:**
- Heading → `### [Game Database & History](https://github.com/bh679/Chess/wiki/Feature:-Local-Storage)`
- Local-first persistence → [Feature: Local Storage](https://github.com/bh679/Chess/wiki/Feature:-Local-Storage)
- Offline resilience → same page
- Idempotent sync → [Feature: Server Sync](https://github.com/bh679/Chess/wiki/Feature:-Server-Sync)
- Server-side storage → same page
- Game history browser → [Feature: Game Browser](https://github.com/bh679/Chess/wiki/Feature:-Game-Browser)
- Replay viewer → [Feature: Replay Viewer](https://github.com/bh679/Chess/wiki/Feature:-Replay-Viewer)

**UI:**
- Captured pieces display → [Feature: Captured Pieces](https://github.com/bh679/Chess/wiki/Feature:-Captured-Pieces) _(requires [[Wiki Feature Audit]] first)_
- Responsive layout → [Feature: Responsive Design](https://github.com/bh679/Chess/wiki/Feature:-Responsive-Design)
- Settings panel → [Feature: Settings Panel](https://github.com/bh679/Chess/wiki/Feature:-Settings-Panel)
- Archive menu → [Feature: Archive Browser](https://github.com/bh679/Chess/wiki/Feature:-Archive-Browser)

#### 2. Fix the Roadmap link

Replace:
```markdown
## Roadmap

See [TODO.md](TODO.md) for planned features and ideas.
```

With:
```markdown
## Roadmap

See the [project roadmap](https://github.com/bh679/Chess/wiki/Roadmap) for planned features, priorities, and status tracking.
```

#### 3. Add a Documentation section

Insert after the project description (line 3), before `## Features`:

```markdown
## Documentation

- [Wiki](https://github.com/bh679/Chess/wiki) — full project documentation
- [Roadmap & Project Board](https://github.com/users/bh679/projects/1) — live feature tracking
- [Agents](https://github.com/bh679/Chess/wiki/Agents) — AI agents that manage and build the project
```

### chess-api (server) README

#### 1. Inline wiki links in existing sections

- `## API Endpoints` → `## [API Endpoints](https://github.com/bh679/chess-api/wiki/Features)`
- `## Database` → `## [Database](https://github.com/bh679/chess-api/wiki/Feature:-SQLite-Database)`

#### 2. Add a Documentation section

Insert after the client repository link (line 5), before `## Version`:

```markdown
## Documentation

- [Wiki](https://github.com/bh679/chess-api/wiki) — full server documentation
- [Roadmap & Project Board](https://github.com/users/bh679/projects/1) — live feature tracking
- [Client Repository](https://github.com/bh679/Chess) — browser-based chess client
```

## Dependencies
- [[Wiki Feature Audit]] — missing feature pages must exist before linking to them | **Status:** Idea | **Page exists:** Yes

## Files Likely Affected

### Chess (client)
- `README.md` — inline wiki links on headings and bullets, fix Roadmap link, add Documentation section

### chess-api (server)
- `README.md` — inline wiki links on API/Database headings, add Documentation section

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2025-02-19
- **Approved:** —
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach — inline links on headings AND bullet points
- [ ] Feature bullet → wiki page mappings are correct
- [ ] Roadmap link updated from TODO.md to wiki
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_Each feature bullet in the README links to its specific wiki page so readers can drill into details. Where multiple bullets map to the same page, only the first gets the link to avoid clutter. Depends on [[Wiki Feature Audit]] to fill any missing pages first._
