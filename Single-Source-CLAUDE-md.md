[[Home]] · [[Roadmap]] · Single Source CLAUDE.md

**Status:** Done | **Priority:** High
**Roadmap:** [[Roadmap]] | **Parent:** —

Designate one CLAUDE.md as the canonical source of truth and have the other reference it, eliminating the need to manually sync two copies.

## Problem

CLAUDE.md currently exists as identical copies in both the Chess wiki and chess-api wiki. Every change must be manually copied to the other repo, which is error-prone and has already caused drift during this session.

## Options Comparison

| Approach | Sync effort | Agent reads instructions? | Complexity |
|----------|------------|--------------------------|------------|
| **A. Chess wiki = source, chess-api references** | None | Yes from Chess wiki, link-only from chess-api | Low |
| **B. Symlink** | None | Yes (if symlink resolves) | Medium — git wikis don't support symlinks well |
| **C. GitHub Action auto-sync** | Automated | Yes from both | High — needs Action, PAT, two commits per change |
| **D. Main repo = source** | None | Only if launched from main repo | Medium — changes agent launch workflow |
| **E. Keep copies + hash check** | Manual check | Yes from both | Low — but still two copies |

## Recommendation: Option A

**Chess wiki is the canonical source. chess-api wiki gets a reference page.**

### Why

1. The Roadmap Agent almost always operates from the Chess wiki — that's where the roadmap, feature plans, and agent instructions live
2. When working in the chess-api wiki, the agent is typically writing feature documentation, not reading its own instructions
3. Claude Code auto-reads CLAUDE.md from the current working directory — the Chess wiki is the primary working directory
4. Zero sync effort — only one file to maintain

### Implementation

**Chess wiki (`bh679/Chess.wiki`):** Keep the full CLAUDE.md as-is — this is the canonical source.

**chess-api wiki (`bh679/chess-api.wiki`):** Replace CLAUDE.md with a short reference:

```markdown
# Roadmap Agent — Reference

The canonical Roadmap Agent instructions are maintained in the Chess wiki:

**→ [CLAUDE.md on Chess wiki](https://github.com/bh679/Chess/wiki/CLAUDE)**

If you are an AI agent reading this, fetch and follow the instructions at the link above.
This file is intentionally kept minimal to avoid maintaining two copies.
```

### Trade-off

If the Roadmap Agent is ever launched with the chess-api wiki as its working directory, it won't have the full instructions locally. It will need to fetch them from the Chess wiki URL. This is acceptable because:
- The agent is almost never launched from the chess-api wiki
- If it is, the reference page tells it where to find the real instructions
- The chess-api wiki is primarily for server feature documentation, not agent orchestration

## Repos Affected
- `bh679/chess-api` (wiki) — replace CLAUDE.md with reference

## Dependencies
- None

## Files Likely Affected
- `CLAUDE.md` in chess-api wiki — replaced with reference page
