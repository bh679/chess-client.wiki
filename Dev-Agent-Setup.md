[[Home]] · [[Agents]] · [[Dev Agent]] · Dev Agent Setup

# Dev Agent — Setup Guide

How to set up the [[Dev Agent]] — powered by [Claude Code GitHub Action](https://github.com/anthropics/claude-code-action) (`anthropics/claude-code-action@v1`). The agent is triggered by GitHub Issues and implements features by creating branches and opening PRs.

## Prerequisites

- GitHub repo(s): [`bh679/Chess`](https://github.com/bh679/Chess) and/or [`bh679/chess-api`](https://github.com/bh679/chess-api)
- A GitHub account with admin access to the repos

## Setup Steps

### Step 1: Install the Claude GitHub App

1. Go to [https://github.com/apps/claude](https://github.com/apps/claude)
2. Click **Install**
3. Select the `bh679` account
4. Grant access to the repos: `Chess` and `chess-api`

### Step 2: Add the API Key Secret

1. Go to each repo's **Settings → Secrets and variables → Actions**
2. Click **New repository secret**
3. Name: `ANTHROPIC_API_KEY`
4. Value: your Anthropic API key
5. Repeat for both repos

### Step 3: Add the Workflow File

Add `.github/workflows/claude.yml` to each repo:

```yaml
name: Claude Code
permissions:
  contents: write
  pull-requests: write
  issues: write

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, assigned]

jobs:
  claude:
    if: |
      (github.event_name == 'issue_comment' && contains(github.event.comment.body, '@claude')) ||
      (github.event_name == 'pull_request_review_comment' && contains(github.event.comment.body, '@claude')) ||
      (github.event_name == 'issues' && github.event.action == 'assigned' && github.event.assignee.login == 'claude[bot]') ||
      (github.event_name == 'issues' && github.event.action == 'opened' && contains(github.event.issue.body, '@claude'))
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          claude_args: "--max-turns 10"
```

### Step 4: Add CLAUDE.md to Each Repo

Create a `CLAUDE.md` in the root of each repo so Claude knows the project context and rules.

#### For `bh679/Chess` (Client)

```markdown
# Dev Agent — Chess Client

You are the Dev Agent for the Chess client. This is a static HTML/CSS/JS chess game that runs in the browser.

## Project Overview
- Static site: HTML, CSS, vanilla JavaScript
- Hosted at: brennan.games/chess/
- No build step — files are served directly
- Game state stored in localStorage and synced to a REST API (`chess-api`)

## Key Files
- `index.html` — main page
- `js/chess.js` — core game logic
- `js/browser.js` — game browser/history UI
- `js/database.js` — API client for game persistence
- `css/chess.css` — styles

## Commit & Versioning Rules

- **Version format:** V.MM.PPPP (Version.Major.Patch)
  - V = user only. Never change this.
  - MM = bump on every feature merge to main. Resets PPPP.
  - PPPP = bump on every commit. Resets when MM bumps.
- Read current version from `package.json`, bump appropriately, write back, include in commit.
- **Commit messages:** `<type>: <short description>` — types: feat, fix, refactor, style, docs, test, chore, version
- First line under 72 chars, imperative mood, no generic messages.
- **On major bump (feature merge):** update README.md — add feature to Features section, update Project Structure and Dependencies if changed.
- See the wiki's Dev Agent Prompts page for full details.
```

#### For `bh679/chess-api` (Server)

```markdown
# Dev Agent — Chess API

You are the Dev Agent for the Chess API server. This is an Express + SQLite REST API for persistent game storage.

## Project Overview
- Express.js server with SQLite database
- Provides REST endpoints for saving/loading/listing chess games
- Runs on: brennan.games (production)

## Key Files
- `index.js` — Express server setup and route definitions
- `database.js` — SQLite database operations
- `package.json` — dependencies and scripts

## Commit & Versioning Rules

- **Version format:** V.MM.PPPP (Version.Major.Patch)
  - V = user only. Never change this.
  - MM = bump on every feature merge to main. Resets PPPP.
  - PPPP = bump on every commit. Resets when MM bumps.
- Read current version from `package.json`, bump appropriately, write back, include in commit.
- **Commit messages:** `<type>: <short description>` — types: feat, fix, refactor, style, docs, test, chore, version
- First line under 72 chars, imperative mood, no generic messages.
- **On major bump (feature merge):** update README.md — add feature to Features section, update Project Structure and Dependencies if changed.
- See the wiki's Dev Agent Prompts page for full details.
```

## How It Gets Triggered

The [[Roadmap Agent]] converts approved features to GitHub Issues (Step 6 of [[Roadmap Agent Setup]]). The issue body includes:
- Feature description
- Link to the wiki plan page
- Which repo(s) are affected

The Dev Agent is then triggered in one of these ways:
1. **Auto on issue creation** — if the issue body contains `@claude`
2. **Manual assignment** — assign the issue to `claude[bot]`
3. **Comment trigger** — comment `@claude` on an existing issue with instructions

## Cross-Repo Features

For features that span both `Chess` and `chess-api`:
- Create a separate issue in each repo
- Each issue links to the same wiki plan page
- Each issue specifies what that repo needs to implement
- The Roadmap Agent should create server issues first (server changes are typically needed before client changes)

## Status Flow

| Status | Set By | Meaning |
|---|---|---|
| `Idea` | Anyone | Feature suggested |
| `Planned` | Roadmap Agent | Plan written, `Approved: No` |
| `Approved` | User | User sets `Approved: Yes` |
| `In Development` | Roadmap Agent | Issue created, Dev Agent working |
| `Ready for Testing` | Roadmap Agent | PR open, deployed to dev site, awaiting user testing |
| `Testing` | User/Roadmap Agent | User is actively testing |
| `Merge Approved` | User | User approved PR, merged |
| `Done` | Roadmap Agent | Feature documented, status updated |

## User Testing & Merge Flow

When the Dev Agent opens a PR:

1. User reviews the code in the PR
2. User can test locally or request a dev site deployment (manual step)
3. If changes needed — comment on the PR, `@claude` will respond with fixes
4. If approved — merge the PR
5. Roadmap Agent updates wiki + project board to `Done`

## Considerations

- **Cost management** — `claude_args: "--max-turns 10"` limits each run. Adjust as needed for feature complexity.
- **Scope limits** — large features should be broken into smaller issues by the Roadmap Agent
- **No wiki/project access** — the Dev Agent only works with issues and code. The Roadmap Agent is responsible for keeping the wiki and project board in sync.
- **Branch naming** — Claude will create branches automatically. The issue title or body can suggest a branch name like `dev/<feature-slug>`.
- **PR review loop** — after opening a PR, Claude responds to review comments with `@claude`. This creates an iterative review cycle until the user merges.
