[[Home]] · [[Roadmap]] · Update READMEs with Wiki Links

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Add links to the relevant wiki pages (Features, Roadmap, Agents) from the README of each repo, so contributors and visitors can easily discover the detailed documentation.

## Workflow

1. Add a Documentation section to the Chess client README
2. Add a Documentation section to the chess-api server README
3. Commit and push both repos

## Repos Affected
- `bh679/Chess` — add Documentation section to README.md
- `bh679/chess-api` — add Documentation section to README.md

## Implementation Approach

### Chess (client) README

Add a **Documentation** section after the existing content (or before the technical sections). Include:

```markdown
## Documentation

- [Features Wiki](https://github.com/bh679/Chess/wiki/Features) — detailed documentation of every implemented feature
- [Roadmap](https://github.com/bh679/Chess/wiki/Roadmap) — feature tracker with statuses, priorities, and approval workflow
- [Agents](https://github.com/bh679/Chess/wiki/Agents) — AI agents that manage and build the project
- [Project Board](https://github.com/users/bh679/projects/1) — live status tracking
- [Server Repository](https://github.com/bh679/chess-api) — companion REST API for game persistence
```

### chess-api (server) README

Add a **Documentation** section:

```markdown
## Documentation

- [Features Wiki](https://github.com/bh679/chess-api/wiki/Features) — detailed documentation of every server feature
- [Roadmap](https://github.com/bh679/Chess/wiki/Roadmap) — shared project roadmap (lives in Chess wiki)
- [Project Board](https://github.com/users/bh679/projects/1) — live status tracking
- [Client Repository](https://github.com/bh679/Chess) — browser-based chess client
```

### Placement

Insert the Documentation section near the top of each README, after the project description and before technical details like setup instructions. This ensures visitors find the wiki links quickly.

## Dependencies
- None

## Files Likely Affected

### Chess (client)
- `README.md` — add Documentation section with wiki links

### chess-api (server)
- `README.md` — add Documentation section with wiki links

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2025-02-19
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] All dependency pages exist (or are flagged as missing)
- [ ] Priority is appropriate
- [ ] Link destinations are correct for each repo

### Notes
_The Chess README already has a Features section in its body. The Documentation section should complement this by linking to the wiki for the full, structured documentation rather than duplicating it._
