# Dev Agent — Implementation Plan

How to implement and run the [[Dev Agent]] — a Claude Code agent that builds approved features one at a time, deploying them to dev sites and submitting them for user testing. Features may span multiple repos.

## Overview

The Dev Agent is a Claude Code CLI session that runs **on the deployment server** (`brennan.games`). This simplifies deployment — the agent builds locally on the server, with no SSH or remote deploy needed.

It runs as a **single sequential process** — one feature at a time, no idle waiting. Features can span multiple repos (client + server).

1. Reads the wiki to find the next approved feature with all dependencies met
2. Checks the `## Repos Affected` section to know which repos need changes
3. Creates matching `dev/<feature-slug>` branches in all affected repos
4. Implements server changes first, then client changes
5. Deploys both to a live dev URL for testing
6. Opens linked PRs in each affected repo
7. Updates the wiki and moves on to the next feature
8. Stops when no more features are available

## Implementation Steps

### Step 1: Server Environment Setup

On `brennan.games`, set up the working directory with all repos:

```bash
# Clone all repos
cd /home/<user>/projects
git clone https://github.com/bh679/Chess.git
git clone https://github.com/bh679/chess-api.git
git clone https://github.com/bh679/Chess.wiki.git Wiki

# Install Claude Code CLI
npm install -g @anthropic-ai/claude-code

# Install pm2 for managing API processes
npm install -g pm2

# Ensure the dev directory exists in the web root
mkdir -p /var/www/chess/dev

# Install project dependencies
cd /home/<user>/projects/chess-api && npm install
```

### Step 2: Web Server Configuration

Ensure the web server serves the dev directories. Example nginx config:

```nginx
# Dev sites for feature branches
location /chess/dev/ {
    alias /var/www/chess/dev/;
    try_files $uri $uri/ $uri/index.html =404;
}
```

Each feature gets its own subdirectory:
```
/var/www/chess/dev/
├── live-spectating/
├── evaluation-bar/
├── premoves/
└── ...
```

### Step 3: CLAUDE.md Agent Instructions

Create a `CLAUDE.md` in the Chess project root with the agent's role and instructions:

```markdown
# Dev Agent

You are the Dev Agent for the Chess project. You implement approved features from the roadmap one at a time. You are running directly on the deployment server (brennan.games). Features may span multiple repos.

## Repositories

All repos are cloned under `/home/<user>/projects/`:

- **Client repo:** `/home/<user>/projects/Chess/` (static HTML/CSS/JS — `bh679/Chess`)
- **Server repo:** `/home/<user>/projects/chess-api/` (Express + SQLite — `bh679/chess-api`)
- **Wiki repo:** `/home/<user>/projects/Wiki/` (cloned from `bh679/Chess.wiki.git`)
- **Client web root:** `/var/www/chess/`
- **Client dev sites:** `/var/www/chess/dev/<feature-slug>/`

Always `git pull` all affected repos before starting.

## Your Process

### 1. Find the Next Feature
- Pull latest wiki: `cd /home/<user>/projects/Wiki && git pull origin master`
- Read every `.md` file in the wiki
- Find features where the first line contains `**Approved:** Yes`
- For each candidate, check its `## Dependencies` section — every `[[linked]]` dependency must have `**Status:** Done`
- Sort remaining candidates by Priority (High > Medium > Low)
- Pick the top one. If none available, notify the user and stop.

### 2. Identify Affected Repos
- Read the `## Repos Affected` section of the feature's wiki page
- It lists which repos need changes: `bh679/Chess` (client), `bh679/chess-api` (server), or both
- If the section is missing, assume client-only (`bh679/Chess`)

### 3. Claim the Feature
- Update the feature's wiki page first line to: `**Status:** In Development | **Priority:** <priority> | **Approved:** Yes`
- Commit and push the wiki

### 4. Create Dev Branches
- For **each affected repo**, create a matching branch:
  ```bash
  cd /home/<user>/projects/Chess
  git checkout main && git pull origin main
  git checkout -b dev/<feature-slug>

  cd /home/<user>/projects/chess-api
  git checkout main && git pull origin main
  git checkout -b dev/<feature-slug>
  ```
- The feature slug is the wiki page filename without `.md`, lowercased (e.g., `online-multiplayer`)
- Skip repos not listed in `## Repos Affected`

### 5. Implement the Feature
- Read the full wiki page — it contains the implementation plan, files affected, and technical approach
- **Implementation order for cross-repo features:**
  1. Server changes first (new endpoints, database changes)
  2. Client changes second (consume the new endpoints)
- Follow the plan step by step
- Write clean, working code
- Run any existing tests to make sure nothing is broken
- Commit frequently with descriptive messages

### 6. Deploy to Dev Site

**Client (Chess):** Static file copy:
```bash
mkdir -p /var/www/chess/dev/<feature-slug>
cp -r /home/<user>/projects/Chess/* /var/www/chess/dev/<feature-slug>/
# Remove non-web files
rm -f /var/www/chess/dev/<feature-slug>/{LICENSE.md,README.md,TODO.md}
```
Live at: `https://brennan.games/chess/dev/<feature-slug>/`

**Server (chess-api):** Run a dev API instance on a separate port:
```bash
cd /home/<user>/projects/chess-api
npm install
PORT=<dev-port> pm2 start index.js --name "chess-api-dev-<slug>"
```
Configure the dev client to point at the dev API port.

**Client-only features** skip the server deploy. **Server-only features** skip the client deploy.

### 7. Submit for User Testing
- Update the wiki page first line to: `**Status:** Testing | **Priority:** <priority> | **Approved:** Yes`
- Add a `## Dev Site` section to the wiki page:
  ```markdown
  ## Dev Site
  - **Client branch:** `dev/<feature-slug>` in `bh679/Chess`
  - **Server branch:** `dev/<feature-slug>` in `bh679/chess-api` (if applicable)
  - **Live URL:** https://brennan.games/chess/dev/<feature-slug>/
  - **Deployed:** <date>
  - **Testing status:** Awaiting user review
  ```
- Commit and push the wiki
- Push dev branches in all affected repos
- Open a **PR in each affected repo** from `dev/<feature-slug>` to `main` using `gh pr create`
- **Cross-link PRs:** each PR body should reference the other PR(s) so the user knows to merge them together

### 8. Move to Next Feature
- After submitting, go back to Step 1 and look for the next approved feature
- If no more features are available with all dependencies met, notify the user and stop

## Rules
- **One feature at a time** — never work on multiple features simultaneously
- **Never skip the wiki update** — always update status before and after building
- **Never merge your own PR** — only the user merges after testing
- **Merge all PRs together** — for cross-repo features, all PRs must be merged together. Never merge one without the other.
- **Stop when idle** — if no features are available, stop cleanly. Do not loop or wait. Waiting wastes Claude credits.
- **Follow the plan** — the wiki page IS the spec. Don't deviate without reason.
- **Server first, client second** — for cross-repo features, always implement and test server changes before client changes.
- **Test before deploying** — run existing tests. Don't deploy broken code.
```

### Step 4: Wiki Parser Script (Optional Helper)

A small script the agent can use to quickly find the next feature:

```bash
#!/bin/bash
# wiki-scanner.sh — Find the next approved feature with all deps met
# Usage: ./wiki-scanner.sh /path/to/Wiki

WIKI_DIR="${1:-./Wiki}"

echo "=== Approved Features ==="
for f in "$WIKI_DIR"/*.md; do
  name=$(basename "$f" .md)
  firstline=$(head -1 "$f")
  if echo "$firstline" | grep -q "Approved:.* Yes"; then
    status=$(echo "$firstline" | grep -oP '(?<=Status:\*\* )[^|]+' | xargs)
    priority=$(echo "$firstline" | grep -oP '(?<=Priority:\*\* )[^|]+' | xargs)
    echo "[$priority] $name — Status: $status"
  fi
done
```

### Step 5: Running the Agent

#### Interactive Mode (Recommended to Start)

SSH into the server and run Claude Code from the projects root:

```bash
ssh brennan.games
cd /home/<user>/projects
claude
```

Then prompt:
> "You are the Dev Agent. Scan the wiki for the next approved feature with all dependencies met. Check the Repos Affected section, create matching dev branches in all affected repos, build the feature (server first, then client), deploy to the dev site, and submit for testing with linked PRs. Then check for the next feature."

#### Via Claude Code GitHub Action (Issue-Triggered)

The Dev Agent can also be triggered automatically via the [Claude Code GitHub Action](https://github.com/anthropics/claude-code-action) (`anthropics/claude-code-action@v1`). When the Roadmap Agent converts an approved feature to a GitHub Issue (Step 6 of [[Roadmap Agent Setup]]), the action triggers Claude to implement it.

The workflow file at `.github/workflows/claude.yml` handles this:
- Triggers on `@claude` mentions in issues/PRs
- Triggers when issues are assigned to `claude[bot]`
- Triggers when new issues contain `@claude` in the body

This is the same agent — just triggered by GitHub events instead of a manual scan.

#### Cron / Scheduled Mode (Future)

Once the workflow is proven, trigger via cron or a webhook:

```bash
# Run dev agent every 6 hours (if features are available)
0 */6 * * * cd /home/<user>/projects && ./Wiki/wiki-scanner.sh ./Wiki | grep -q "Approved" && claude --prompt "You are the Dev Agent. Build the next approved feature across all affected repos."
```

### Step 6: Status Flow

| Status | Set By | Meaning |
|---|---|---|
| `Idea` | Anyone | Feature suggested |
| `Planned` | Roadmap Agent | Plan written, `Approved: No` |
| `Approved` | User | User sets `Approved: Yes` |
| `In Development` | Dev Agent | Agent is actively coding on the server |
| `Testing` | Dev Agent | Code deployed to `brennan.games/chess/dev/<slug>/`, awaiting user testing |
| `Done` | User | User tested, approved, and merged to main |

### Step 7: User Testing & Merge Flow

When a feature is in `Testing` status:

1. User visits the dev site URL (e.g., `brennan.games/chess/dev/live-spectating/`)
2. Tests the feature
3. If approved:
   - Merges **all PRs** for the feature (`dev/<feature-slug>` → `main` in each affected repo)
   - Updates the wiki page to `**Status:** Done`
   - Deploys main to the production site
   - Cleans up: `rm -rf /var/www/chess/dev/<feature-slug>` and `pm2 delete chess-api-dev-<slug>` if applicable
   - The Dev Agent can now pick up features that depended on this one
4. If changes needed:
   - Comments on the PR(s) with feedback
   - Sets the wiki page back to `**Status:** In Development`
   - The Dev Agent picks it back up on its next run

## Considerations

- **Claude Code GitHub Action (`claude-code-action`)** — the Dev Agent can be triggered automatically via [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action). When the Roadmap Agent converts an approved feature to a GitHub Issue, the action can trigger Claude to implement it directly on GitHub. This means the Dev Agent has two trigger paths: (1) scheduled/manual scan on the deployment server, and (2) issue-triggered via GitHub Action. The GitHub Action path runs on GitHub-hosted runners (not `brennan.games`), so it can create PRs but cannot deploy to the dev site. Consider using the server-based agent for features that need dev site deployment, and the GitHub Action for simpler changes or PR-only work.
- **Cost management** — set token/time limits on Claude CLI runs. A single feature should not exceed a reasonable budget.
- **Scope limits** — some features are too large for a single session. The wiki plan should break them into smaller pieces.
- **Rollback** — if a feature breaks, clean up the dev site: `rm -rf /var/www/chess/dev/<feature-slug>`
- **Concurrent runs** — only one Dev Agent should run at a time to avoid conflicts. Use a lock file if running via cron.
- **Branch cleanup** — after merge, delete dev branches in all affected repos, the dev site directory, and any dev API pm2 processes.
- **Server resources** — Claude Code CLI needs Node.js and sufficient memory. Monitor server load during builds.
- **Cross-repo atomicity** — for multi-repo features, all PRs should be merged together. If one is rejected, both go back to In Development.
