[[Home]] · [[Roadmap]] · Allowlist Wiki Writes

**Status:** Planned | **Priority:** High | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

Eliminate the repeated permission prompts when the Roadmap Agent creates new wiki pages, by configuring Claude Code's `allowedTools` to pre-authorise file writes within the wiki directories.

## Problem

Every time the Roadmap Agent creates a new wiki page (feature plans, feature documentation, etc.), Claude Code asks the user for write permission because the file path is new. This happens dozens of times during a single planning session — each new `Feature:-*.md` page, each roadmap page, each wiki edit triggers a prompt.

This friction slows down the workflow and requires the user to babysit the agent during bulk operations.

## Workflow

1. Create `.claude/settings.json` in the Chess wiki repo
2. Add `Write` and `Edit` permission rules scoped to the wiki directory
3. Test that new file writes no longer prompt
4. Document the permission configuration in CLAUDE.md

## Repos Affected
- `bh679/Chess` (wiki) — add `.claude/settings.json`

## Implementation Approach

Add a `.claude/settings.json` file in the Chess wiki repo that pre-authorises Write and Edit operations within the wiki directory. Claude Code reads this file on startup and grants the specified permissions automatically.

### `.claude/settings.json`

```json
{
  "permissions": {
    "allow": [
      "Edit(//Users/brennanhatton/Projects/Chess/Wiki/**)",
      "Write(//Users/brennanhatton/Projects/Chess/Wiki/**)"
    ]
  }
}
```

### Why not chess-api wiki?

The chess-api wiki's CLAUDE.md is now a reference to the Chess wiki (see [[Single Source CLAUDE.md]]). The Roadmap Agent rarely writes to the chess-api wiki — and when it does (feature documentation after merge), it's a small number of files. The Chess wiki is where the bulk of file creation happens.

If needed later, a similar settings file can be added to the chess-api wiki.

### Why not user-level settings?

User-level settings (`~/.claude/settings.json`) would be broader and wouldn't be version-controlled with the project. Project-level settings are self-documenting and portable.

## Dependencies
- None

## Files Likely Affected

### Chess wiki
- New `.claude/settings.json` — permission configuration

### CLAUDE.md
- Add a note about the settings file under Data Sources or Rules

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2025-02-19
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach — `.claude/settings.json` with Write/Edit permissions
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] All dependency pages exist (or are flagged as missing)
- [ ] Priority is appropriate
- [ ] Permission scope is appropriate (wiki directory only, not broader)

### Notes
_The permission paths use absolute paths. If the project is cloned to a different location, the paths will need updating. Consider using a wildcard pattern like `//Users/*/Projects/Chess/Wiki/**` for portability._
