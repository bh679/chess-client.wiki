[[Home]] · [[Features]] · Blogging Agent

# Feature: Blogging Agent

**Status:** Implemented | **Module:** `.github/workflows/weekly-blog.yml` | **Category:** Automation

## Overview

Automated weekly blog post generation via GitHub Actions. Every Monday, the agent fetches project board data, recent commits, merged PRs, and closed issues, then uses Claude Code to generate a blog post and publish it to a GitHub wiki.

## Two Agents

### 1. Chess Blog (per-project)
- **Workflow:** [`bh679/chess-client`](https://github.com/bh679/chess-client) → `.github/workflows/weekly-blog.yml`
- **Schedule:** Every Monday at 9:00 AM UTC
- **Publishes to:** [chess-project wiki](https://github.com/bh679/chess-project/wiki/Development-Blog)
- **Wiki pages:** `Blog:-YYYY-MM-DD.md` (index: `Development-Blog.md`)
- **Data sources:** Chess project board (GraphQL), git log (chess-client + chess-api), merged PRs, closed issues
- **State tracking:** `blog/state.json` in chess-client repo — snapshot for weekly diffing

### 2. All-Projects Blog (cross-project)
- **Workflow:** [`bh679/weekly-blog`](https://github.com/bh679/weekly-blog) → `.github/workflows/weekly-blog.yml`
- **Schedule:** Every Monday at 10:00 AM UTC
- **Publishes to:** [weekly-blog wiki](https://github.com/bh679/weekly-blog/wiki/Development-Blog)
- **Wiki pages:** `Blog:-YYYY-MM-DD.md` (index: `Development-Blog.md`)
- **Data sources:** GitHub Events API (all repos), per-repo commits/PRs, Chess project board
- **State tracking:** `state.json` in weekly-blog repo

## User-Facing Behaviour

- Blog posts are generated automatically every Monday and published to GitHub wikis
- Posts are wiki pages with breadcrumb navigation (`[[Home]] · [[Development-Blog]] · Blog: YYYY-MM-DD`)
- The `Development-Blog` index page is auto-updated with each new post
- Both agents support manual triggering via GitHub Actions "Run workflow"

## Technical Details

### Architecture

```
Workflow run
  ├── Fetch data (bash script → JSON)
  ├── Clone wiki repo (git clone *.wiki.git)
  ├── Install Claude Code v2.1.18
  └── claude-code-action
        ├── Read data JSON + existing wiki posts
        ├── Write new Blog:-YYYY-MM-DD.md to wiki-checkout/
        ├── Update Development-Blog.md index
        ├── Update state.json in source repo
        ├── git push wiki-checkout (wiki repo)
        └── git push source repo (state only)
```

### Data Collection Scripts

| Agent | Script | Output |
|-------|--------|--------|
| Chess | `.github/scripts/fetch-chess-data.sh` | `/tmp/chess-blog-data.json` |
| All-Projects | `.github/scripts/fetch-all-data.sh` | `/tmp/weekly-blog-data.json` |

### Blog Generation

The workflow uses [`anthropics/claude-code-action@v1`](https://github.com/anthropics/claude-code-action) with a Claude Max subscription OAuth token. A specific Claude Code version (v2.1.18) is installed to avoid an AJV SDK validation bug in newer versions. Claude Code receives:
- The collected data as JSON
- Previous blog posts (from wiki) for style reference
- Structured instructions for the wiki page format

### Blog Writing Guidelines

These guidelines are embedded in both workflow prompts and govern how Claude generates each post.

**Structure:**
1. Breadcrumb line
2. H1 title — sharp and descriptive
3. Link to relevant project(s)

**Headings (H2):**
- Tell the full story in the headings, as short as possible
- Short, sharp, to the point
- Use subheadings (H3) the same way if needed

**For every heading section:**
- Short paragraph (1-5 sentences) OR concise bullet points — no fluff
- Include an image every second heading
- Bullet points show extent of content — can link to feature docs
- End each section with a relevant call to action

**Paragraphs:** 1-5 sentences only. Short, engaging, no fluff.

**Ending:** Call to action — "Try the latest here" with a link, and identify a target audience to share with.

No YAML frontmatter — wiki pages use breadcrumb navigation instead.

### Wiki Page Template

```markdown
[[Home]] · [[Development-Blog]] · Blog: YYYY-MM-DD

# Sharp Descriptive Title

[Chess](https://brennan.games/chess/) | [GitHub](https://github.com/bh679/chess-client)

## Heading Tells the Full Story
Short paragraph. 1-5 sentences max.

## Another Section With Image
![description](image-url)
- Concise bullet points
- Link to [[Feature:-Name]] docs

## Coming Up
What's next.

---
**Try the latest:** [brennan.games/chess](https://brennan.games/chess/)
Share this with [target audience].
```

### Wiki Page Naming

`Blog:-YYYY-MM-DD.md` → renders as "Blog: YYYY-MM-DD" in the GitHub wiki sidebar. This follows the existing `Feature:-Name.md` convention used in the Chess Wiki.

## Configuration

| Setting | Value | Location |
|---------|-------|----------|
| Chess blog schedule | Monday 9am UTC | `chess-client/.github/workflows/weekly-blog.yml` |
| All-projects schedule | Monday 10am UTC | `weekly-blog/.github/workflows/weekly-blog.yml` |
| AI engine | `claude-code-action@v1` + Claude Code v2.1.18 (OAuth) | Workflow YAML |
| Chess wiki | `bh679/chess-project.wiki.git` | Workflow clone step |
| Weekly wiki | `bh679/weekly-blog.wiki.git` | Workflow clone step |

### Required Secrets

| Secret | Repos | Purpose |
|--------|-------|---------|
| `CLAUDE_CODE_OAUTH_TOKEN` | chess-client, weekly-blog | Claude Max subscription OAuth token (via `claude setup-token`) |
| `PROJECT_PAT` | chess-client, weekly-blog | GitHub PAT for project board GraphQL and wiki push access |

## Integration

- **Project Board** — reads all items and field values via GraphQL API
- **GitHub Events API** — (all-projects only) reads activity across all bh679 repos
- **Claude Code Action** — generates blog content via Claude Max subscription (OAuth token)
- **GitHub Wikis** — blog posts published as wiki pages via git push
