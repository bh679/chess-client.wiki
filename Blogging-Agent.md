[[Home]] · [[Roadmap]] · Blogging Agent

**Status:** Planned | **Priority:** Medium | **Approved:** No
**Roadmap:** [[Roadmap]] | **Parent:** —

An AI agent that publishes weekly blog posts summarising roadmap development progress. Each week, the agent reviews what changed on the project board and wiki, then generates and publishes a blog post.

## Workflow
1. Agent runs on a weekly schedule (every Monday via GitHub Actions cron)
2. Reads the project board via GraphQL to get current statuses
3. Compares current statuses to the previous week's snapshot (stored in `blog/state.json`)
4. Drafts a blog post covering:
   - Features completed this week
   - Features that moved forward (e.g., Idea → Planned, Planned → Approved)
   - Current priorities and what's coming next
   - Notable technical decisions or milestones
5. Publishes the post as a markdown file in the `blog/` directory
6. Commits an updated snapshot of the current roadmap state for next week's comparison

## Repos Affected
- `bh679/Chess` — GitHub Action workflow, blog post storage, snapshot data

## Implementation Approach

### 1. GitHub Action workflow (`.github/workflows/weekly-blog.yml`)
- **Trigger:** `schedule: cron: '0 9 * * 1'` (every Monday at 9am UTC)
- **Also:** `workflow_dispatch` for manual runs
- Uses `anthropics/claude-code-action@v1` to generate blog content
- Steps:
  1. Checkout repo
  2. Fetch project board data via `gh project item-list 1 --owner bh679 --format json`
  3. Read previous snapshot from `blog/state.json`
  4. Pass both to Claude with a prompt to generate the blog post
  5. Write output to `blog/YYYY-MM-DD.md`
  6. Update `blog/state.json` with current snapshot
  7. Commit and push

### 2. Blog post template
Each post follows a consistent format:
```markdown
# Week of YYYY-MM-DD — Roadmap Update

## Completed This Week
- Feature X — merged and live

## Progress
- Feature Y moved from Idea → Planned
- Feature Z approved, in development

## Coming Up
- Top priority items for next week

## Stats
- X features done, Y in progress, Z planned
```

### 3. State snapshot (`blog/state.json`)
Stores a snapshot of all project items with their statuses:
```json
{
  "date": "2026-02-18",
  "items": [
    { "title": "Board Analysis", "status": "Planned", "priority": "Medium" },
    ...
  ]
}
```

### 4. Blog index (`blog/README.md`)
Auto-generated index linking to all blog posts, newest first.

### 5. Publishing
Start with markdown files in the `blog/` directory (simplest). Future options:
- GitHub Pages (render markdown as a blog)
- External platform API (Medium, Dev.to)

## Dependencies
- [[Roadmap Agent]] — needs the roadmap to be actively maintained | **Status:** Idea | **Page exists:** Yes
- [[Dev Agent]] — needs the dev pipeline operational for features to complete | **Status:** Idea | **Page exists:** Yes

## Files Likely Affected

### Chess (client)
- New `.github/workflows/weekly-blog.yml` — cron-triggered Action
- New `blog/` directory — published blog posts
- New `blog/state.json` — roadmap snapshot for weekly diffing
- New `blog/README.md` — auto-generated blog index

## Approval
- **Proposed by:** Roadmap Agent
- **Date:** 2026-02-18
- **Approved:** No
- **Approved by:** —
- **Approval date:** —

### What's being approved
- [ ] Implementation approach (GitHub Action + Claude Code Action)
- [ ] Blog post format and template
- [ ] Publishing method (markdown files in repo)
- [ ] Files affected
- [ ] Dependencies are listed with correct statuses
- [ ] Priority is appropriate

### Notes
_This agent is low-risk and independent of the main codebase. It only reads project data and writes markdown files. Can be implemented and tested without affecting gameplay features._
