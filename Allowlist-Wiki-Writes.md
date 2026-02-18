[[Home]] · [[Roadmap]] · Allowlist Wiki Writes

**Status:** Idea | **Priority:** High
**Roadmap:** [[Roadmap]] | **Parent:** —

Eliminate the repeated permission prompts when the Roadmap Agent creates new wiki pages, by configuring Claude Code's `allowedTools` to pre-authorise file writes within the wiki directories.

## Problem

Every time the Roadmap Agent creates a new wiki page (feature plans, feature documentation, etc.), Claude Code asks the user for write permission because the file path is new. This happens dozens of times during a single planning session — each new `Feature:-*.md` page, each roadmap page, each wiki edit triggers a prompt.

This friction slows down the workflow and requires the user to babysit the agent during bulk operations.

## Proposed Solution

Add an `.claude/settings.json` (or `.claude/settings.local.json`) file in each wiki repo that pre-authorises write operations within the repo directory. Claude Code supports an `allowedTools` configuration that can grant blanket permission for specific tool+path patterns.

### Option A: Project-level settings (recommended)

Create `.claude/settings.json` in both wiki repos:

**Chess wiki (`bh679/Chess.wiki`):**
```json
{
  "permissions": {
    "allow": [
      "Write(/Users/*/Projects/Chess/Wiki/**)",
      "Edit(/Users/*/Projects/Chess/Wiki/**)"
    ]
  }
}
```

**chess-api wiki (`bh679/chess-api.wiki`):**
```json
{
  "permissions": {
    "allow": [
      "Write(/Users/*/Projects/*/chess-api.wiki/**)",
      "Edit(/Users/*/Projects/*/chess-api.wiki/**)"
    ]
  }
}
```

### Option B: User-level settings

Add to `~/.claude/settings.json`:
```json
{
  "permissions": {
    "allow": [
      "Write(~/Projects/Chess/Wiki/**)",
      "Edit(~/Projects/Chess/Wiki/**)"
    ]
  }
}
```

This is broader but covers any wiki the user works with.

### Option C: Per-session allowlist via CLI flag

When launching Claude Code for roadmap work, pass:
```bash
claude --allowedTools "Write,Edit"
```

This grants write/edit permission for the entire session. Simplest but least granular.

## Recommendation

**Option A** is the best balance — it's scoped to the wiki directories only, persists across sessions, and doesn't require remembering CLI flags. It also self-documents the permission model in the repo.

## Repos Affected
- `bh679/Chess` (wiki) — add `.claude/settings.json`
- `bh679/chess-api` (wiki) — add `.claude/settings.json`

## Dependencies
- None

## Files Likely Affected
- New `.claude/settings.json` in each wiki repo
