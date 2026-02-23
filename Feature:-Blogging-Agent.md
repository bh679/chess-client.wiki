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
- **Wiki pages:** `Blog:-<Title-Slug>.md` (index: `Development-Blog.md`)
- **Data sources:** Chess project board (GraphQL), git log (chess-client + chess-api), merged PRs, closed issues
- **State tracking:** `blog/state.json` in chess-client repo — snapshot for weekly diffing

### 2. All-Projects Blog (cross-project)
- **Workflow:** [`bh679/weekly-blog`](https://github.com/bh679/weekly-blog) → `.github/workflows/weekly-blog.yml`
- **Schedule:** Every Monday at 10:00 AM UTC
- **Publishes to:** [weekly-blog wiki](https://github.com/bh679/weekly-blog/wiki) (Home page is the blog index)
- **Wiki pages:** `Blog:-<Title-Slug>.md` (index: `Home.md`)
- **Data sources:** GitHub Events API (all repos), per-repo commits/PRs, Chess project board
- **State tracking:** `state.json` in weekly-blog repo

## User-Facing Behaviour

- Blog posts are generated automatically every Monday and published to GitHub wikis
- Posts are wiki pages named by title (e.g. `Blog:-User-Accounts-Are-Live.md`)
- Chess blog: `Development-Blog.md` index is auto-updated with each new post
- Weekly blog: `Home.md` IS the blog index (no separate Development-Blog page)
- Both agents support manual triggering via GitHub Actions "Run workflow"

## Technical Details

### Architecture

```
Workflow run
  ├── Fetch data (bash script → JSON)
  ├── Clone wiki repo (git clone *.wiki.git)
  ├── Install Claude Code v2.1.18
  └── claude-code-action
        ├── Read blog-post-guidelines.md + blog-index-template.md
        ├── Read data JSON + existing wiki posts
        ├── Write new Blog:-<Title-Slug>.md to wiki-checkout/
        ├── Update index page (Development-Blog.md or Home.md)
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
- Blog writing guidelines from a template file (`blog-post-guidelines.md`)
- Blog index page template from a template file (`blog-index-template.md`)
- Previous blog posts (from wiki) for style reference

### Template Files

Guidelines and templates are stored as separate files in each repo so they can be updated independently of the workflow YAML.

| File | Location | Purpose |
|------|----------|---------|
| `blog-post-guidelines.md` | `chess-client/blog/`, `weekly-blog/` | Writing style, structure, headings, formatting rules |
| `blog-index-template.md` | `chess-client/blog/`, `weekly-blog/` | Development-Blog.md index page format |

The workflow prompt instructs Claude to read these files as its first two steps before generating any content.

### Blog Index Format

Index pages use H2 headings with standard markdown links (NOT `[[wiki-link]]` syntax, which doesn't work reliably in H2 headings):

```markdown
## [Blog Post Title](/bh679/chess-project/wiki/Blog:-Title-Slug)
YYYY-MM-DD — Chess
1-2 sentence abstract describing the key changes.
```

- Chess blog index: `Development-Blog.md` (separate page), links use `/bh679/chess-project/wiki/Blog:-...`
- Weekly blog index: `Home.md` (the wiki home page IS the index), links use `/bh679/weekly-blog/wiki/Blog:-...`

### Wiki Page Naming

`Blog:-<Title-Slug>.md` — blog posts are named by title, not date. The title is converted to a hyphenated slug (e.g. `Blog:-User-Accounts-Are-Live.md`). This follows the `Feature:-Name.md` convention used in the Chess Wiki.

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
