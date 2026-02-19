[[Home]] · [[Roadmap]] · Update READMEs with Wiki Links

**Status:** Planned | **Priority:** Medium
**Roadmap:** [[Roadmap]] | **Parent:** —

Add wiki links to both repo READMEs — both inline alongside existing feature descriptions and as a compact Documentation section for cross-cutting links.

## Workflow

1. Add inline wiki links to existing feature descriptions in the Chess client README
2. Replace the outdated Roadmap link (currently points to TODO.md)
3. Add a compact Documentation section for cross-cutting links (Project Board, Agents, wiki home)
4. Add inline wiki links and a Documentation section to the chess-api server README
5. Commit and push both repos

## Repos Affected
- `bh679/Chess` — update README.md with inline links + Documentation section
- `bh679/chess-api` — update README.md with inline links + Documentation section

## Implementation Approach

### Chess (client) README

#### 1. Inline wiki links in feature headings

Link each feature section heading to its corresponding wiki Features page anchor or individual feature page:

- `### Core Gameplay` → `### [Core Gameplay](https://github.com/bh679/Chess/wiki/Features)`
- `### AI Opponents` → `### [AI Opponents](https://github.com/bh679/Chess/wiki/Feature:-AI-Opponents)`
- `### Interactive Player Bars` → `### [Interactive Player Bars](https://github.com/bh679/Chess/wiki/Feature:-Player-Config)`
- `### Timers` → `### [Timers](https://github.com/bh679/Chess/wiki/Feature:-Time-Controls)`
- `### Art Styles` → `### [Art Styles](https://github.com/bh679/Chess/wiki/Feature:-Art-Styles)`
- `### Animations` → `### [Animations](https://github.com/bh679/Chess/wiki/Feature:-Combat-Animations)`
- `### Game Database & History` → `### [Game Database & History](https://github.com/bh679/Chess/wiki/Feature:-Local-Storage)`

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
- None

## Files Likely Affected

### Chess (client)
- `README.md` — inline wiki links on feature headings, fix Roadmap link, add Documentation section

### chess-api (server)
- `README.md` — inline wiki links on API/Database headings, add Documentation section

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2025-02-19
- **Approved:** —
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach — inline links + compact Documentation section
- [ ] Feature heading → wiki page mappings are correct
- [ ] Roadmap link updated from TODO.md to wiki
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_Inline links on feature headings let readers discover detailed wiki documentation naturally while reading the README. The compact Documentation section covers cross-cutting links (Project Board, Agents) that don't belong inline._
