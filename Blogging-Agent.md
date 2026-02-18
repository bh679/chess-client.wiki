**Status:** Idea | **Priority:** Medium

An AI agent that publishes weekly blog posts summarising roadmap development progress. Each week, the agent reviews what features were implemented, what moved through the pipeline, and what's coming next — then generates and publishes a blog post.

## Workflow
1. Agent runs on a weekly schedule (e.g. every Monday via GitHub Actions cron)
2. Reads the [[Roadmap]] and project board to identify changes since the last post
3. Compares current statuses to the previous week's snapshot
4. Drafts a blog post covering:
   - Features completed this week
   - Features that moved forward (e.g. Idea → Planned, Planned → Approved)
   - Current priorities and what's coming next
   - Any notable technical decisions or milestones
5. Publishes the post (format/platform TBD)
6. Commits a snapshot of the current roadmap state for next week's comparison

## Repos Affected
- `bh679/Chess` — GitHub Action workflow, blog post storage, snapshot data

## Implementation Approach
- GitHub Action with a weekly cron schedule
- Reads project board via GraphQL and wiki pages for context
- Uses Claude to generate the blog post content
- Could publish as:
  - Markdown files in a `/blog` directory (simplest)
  - GitHub Pages blog
  - External platform via API (Medium, Dev.to, etc.)
- Maintains a state file (JSON) tracking last week's roadmap snapshot for diffing

## Dependencies
- [[Dev Agent]] — needs the dev pipeline operational
- [[Roadmap Agent]] — needs the roadmap to be actively maintained

## Files Likely Affected

### Chess (client)
- `.github/workflows/weekly-blog.yml` — cron-triggered Action
- `.github/scripts/generate-blog.sh` — blog generation script
- `blog/` — published blog posts
- `blog/state.json` — roadmap snapshot for weekly diffing
