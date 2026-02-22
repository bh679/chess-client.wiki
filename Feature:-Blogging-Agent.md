[[Home]] · [[Features]] · Blogging Agent

# Feature: Blogging Agent

**Status:** Implemented | **Module:** `.github/workflows/weekly-blog.yml` | **Category:** Automation

## Overview

Automated weekly blog post generation via GitHub Actions. Every Monday, the agent fetches project board data, recent commits, merged PRs, and closed issues, then calls the Anthropic API to generate a blog post summarising the week's development activity.

## Two Agents

### 1. Chess Blog (per-project)
- **Repo:** [`bh679/chess-client`](https://github.com/bh679/chess-client)
- **Schedule:** Every Monday at 9:00 AM UTC
- **Output:** `blog/posts/YYYY-MM-DD.md`
- **Data sources:** Chess project board (GraphQL), git log (chess-client + chess-api), merged PRs, closed issues
- **State tracking:** `blog/state.json` — snapshot for weekly diffing

### 2. All-Projects Blog (cross-project)
- **Repo:** [`bh679/weekly-blog`](https://github.com/bh679/weekly-blog)
- **Schedule:** Every Monday at 10:00 AM UTC
- **Output:** `posts/YYYY-MM-DD.md`
- **Data sources:** GitHub Events API (all repos), per-repo commits/PRs, Chess project board
- **State tracking:** `state.json`

## User-Facing Behaviour

- Blog posts are generated automatically every Monday
- Posts follow a consistent template with frontmatter (title, date, summary)
- Blog index (`README.md` / `blog/README.md`) is auto-updated with each new post
- Both agents support manual triggering via GitHub Actions "Run workflow"
- WordPress publishing is designed but not yet implemented (gated behind `vars.WP_ENABLED`)

## Technical Details

### Data Collection Script

Each agent has a fetch script that collects data into a JSON file:

| Agent | Script | Output |
|-------|--------|--------|
| Chess | `.github/scripts/fetch-chess-data.sh` | `/tmp/chess-blog-data.json` |
| All-Projects | `.github/scripts/fetch-all-data.sh` | `/tmp/weekly-blog-data.json` |

The Chess script reuses the same GraphQL query pattern as `update-scores.sh`.

### Blog Generation

The workflow uses [`anthropics/claude-code-action@v1`](https://github.com/anthropics/claude-code-action) with a Claude Max subscription OAuth token. Claude Code receives:
- The collected data as JSON
- Previous blog posts for style reference
- Structured instructions for the blog format

### Blog Post Format

```markdown
---
title: "This Week in Chess: ..."
date: YYYY-MM-DD
summary: "..."
---
# This Week in Chess: ...
## Completed This Week
## Progress
## Coming Up
## Stats
```

## Configuration

| Setting | Value | Location |
|---------|-------|----------|
| Chess blog schedule | Monday 9am UTC | `.github/workflows/weekly-blog.yml` |
| All-projects schedule | Monday 10am UTC | `weekly-blog/.github/workflows/weekly-blog.yml` |
| AI engine | `claude-code-action@v1` (OAuth) | Workflow YAML |
| WordPress publishing | Disabled | `vars.WP_ENABLED` (future) |

### Required Secrets

| Secret | Repos | Purpose |
|--------|-------|---------|
| `CLAUDE_CODE_OAUTH_TOKEN` | chess-client, weekly-blog | Claude Max subscription OAuth token (via `claude setup-token`) |
| `PROJECT_PAT` | chess-client, weekly-blog | GitHub PAT for project board GraphQL |

## Integration

- **Project Board** — reads all items and field values via GraphQL API
- **GitHub Events API** — (all-projects only) reads activity across all bh679 repos
- **Claude Code Action** — generates blog content via Claude Max subscription (OAuth token)
- **WordPress REST API** — future integration for publishing to WordPress
