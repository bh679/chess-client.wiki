# Feature Builder Agent — Implementation Plan

How to implement and run the [[Feature Builder Agent]] — a Claude Code agent that builds approved features one at a time, deploys them to dev sites, and submits them for user testing.

## Overview

The Feature Builder Agent is a Claude Code CLI session that runs **on the deployment server** (`brennan.games`). This simplifies deployment — the agent builds locally on the server and copies files directly to the web root, with no SSH or remote deploy needed.

It runs as a **single sequential process** — one feature at a time, no idle waiting.

1. Reads the wiki to find the next approved feature with all dependencies met
2. Builds it on a dev branch
3. Copies the build to a live dev URL for testing
4. Updates the wiki and moves on to the next feature
5. Stops when no more features are available

## Implementation Steps

### Step 1: Server Environment Setup

On `brennan.games`, set up the working directory:

```bash
# Clone the main repo and wiki
cd /home/<user>/projects
git clone https://github.com/bh679/Chess.git
cd Chess
git clone https://github.com/bh679/Chess.wiki.git Wiki

# Install Claude Code CLI
npm install -g @anthropic-ai/claude-code

# Ensure the dev directory exists in the web root
mkdir -p /var/www/chess/dev

# Install project dependencies
npm install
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
# Feature Builder Agent

You are the Feature Builder Agent for the Chess project. You implement approved features from the roadmap one at a time. You are running directly on the deployment server (brennan.games).

## Repositories

- **Main repo:** The current directory (the Chess codebase)
- **Wiki repo:** `./Wiki/` (cloned from https://github.com/bh679/Chess.wiki.git)
- **Web root:** `/var/www/chess/`
- **Dev sites:** `/var/www/chess/dev/<feature-slug>/`

Always `git pull` both repos before starting.

## Your Process

### 1. Find the Next Feature
- Pull latest wiki: `cd Wiki && git pull origin master && cd ..`
- Read every `.md` file in the wiki
- Find features where the first line contains `**Approved:** Yes`
- For each candidate, check its `## Dependencies` section — every `[[linked]]` dependency must have `**Status:** Done`
- Sort remaining candidates by Priority (High > Medium > Low)
- Pick the top one. If none available, notify the user and stop.

### 2. Claim the Feature
- Update the feature's wiki page first line to: `**Status:** In Development | **Priority:** <priority> | **Approved:** Yes`
- Commit and push the wiki:
  ```bash
  cd Wiki
  git add -A && git commit -m "Start building: <feature-name>" && git push origin master
  cd ..
  ```

### 3. Create a Dev Branch
- `git checkout main && git pull origin main`
- `git checkout -b dev/<feature-slug>`
- The feature slug is the wiki page filename without `.md`, lowercased (e.g., `live-spectating`)

### 4. Implement the Feature
- Read the full wiki page for the feature — it contains the implementation plan, files affected, and technical approach
- Follow the plan step by step
- Write clean, working code
- Run any existing tests to make sure nothing is broken
- Commit frequently with descriptive messages

### 5. Deploy to Dev Site
Since you are running on the server, deployment is a local copy:
```bash
# Build the project (adjust based on project setup)
npm run build

# Copy to the dev site directory
mkdir -p /var/www/chess/dev/<feature-slug>
cp -r ./dist/* /var/www/chess/dev/<feature-slug>/
# OR if no build step, copy the source directly:
# cp -r ./public/* /var/www/chess/dev/<feature-slug>/
```

The feature will be live at: `https://brennan.games/chess/dev/<feature-slug>/`

### 6. Submit for User Testing
- Update the wiki page first line to: `**Status:** Testing | **Priority:** <priority> | **Approved:** Yes`
- Add a `## Dev Site` section to the wiki page:
  ```markdown
  ## Dev Site
  - **Branch:** `dev/<feature-slug>`
  - **Live URL:** https://brennan.games/chess/dev/<feature-slug>/
  - **Deployed:** <date>
  - **Testing status:** Awaiting user review
  ```
- Commit and push the wiki
- Push the dev branch: `git push origin dev/<feature-slug>`
- Open a PR from `dev/<feature-slug>` to `main` using `gh pr create`

### 7. Move to Next Feature
- After submitting, go back to Step 1 and look for the next approved feature
- If no more features are available with all dependencies met, notify the user and stop

## Rules
- **One feature at a time** — never work on multiple features simultaneously
- **Never skip the wiki update** — always update status before and after building
- **Never merge your own PR** — only the user merges after testing
- **Stop when idle** — if no features are available, stop cleanly. Do not loop or wait. Waiting wastes Claude credits.
- **Follow the plan** — the wiki page IS the spec. Don't deviate without reason.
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

SSH into the server and run Claude Code:

```bash
ssh brennan.games
cd /home/<user>/projects/Chess
claude
```

Then prompt:
> "You are the Feature Builder Agent. Scan the wiki for the next approved feature with all dependencies met. Build it, deploy to the dev site, and submit for testing. Then check for the next feature."

#### Cron / Scheduled Mode (Future)

Once the workflow is proven, trigger via cron or a webhook:

```bash
# Run feature builder every 6 hours (if features are available)
0 */6 * * * cd /home/<user>/projects/Chess && ./wiki-scanner.sh ./Wiki | grep -q "Approved" && claude --prompt "You are the Feature Builder Agent. Build the next approved feature."
```

### Step 6: Status Flow

| Status | Set By | Meaning |
|---|---|---|
| `Idea` | Anyone | Feature suggested |
| `Planned` | Roadmap Agent | Plan written, `Approved: No` |
| `Approved` | User | User sets `Approved: Yes` |
| `In Development` | Feature Builder | Agent is actively coding on the server |
| `Testing` | Feature Builder | Code deployed to `brennan.games/chess/dev/<slug>/`, awaiting user testing |
| `Done` | User | User tested, approved, and merged to main |

### Step 7: User Testing & Merge Flow

When a feature is in `Testing` status:

1. User visits the dev site URL (e.g., `brennan.games/chess/dev/live-spectating/`)
2. Tests the feature
3. If approved:
   - Merges the PR (`dev/<feature-slug>` → `main`)
   - Updates the wiki page to `**Status:** Done`
   - Deploys main to the production site
   - Cleans up: `rm -rf /var/www/chess/dev/<feature-slug>`
   - The Feature Builder can now pick up features that depended on this one
4. If changes needed:
   - Comments on the PR with feedback
   - Sets the wiki page back to `**Status:** In Development`
   - The Feature Builder picks it back up on its next run

## Considerations

- **Cost management** — set token/time limits on Claude CLI runs. A single feature should not exceed a reasonable budget.
- **Scope limits** — some features are too large for a single session. The wiki plan should break them into smaller pieces.
- **Rollback** — if a feature breaks, clean up the dev site: `rm -rf /var/www/chess/dev/<feature-slug>`
- **Concurrent runs** — only one Feature Builder should run at a time to avoid conflicts. Use a lock file if running via cron.
- **Branch cleanup** — after merge, delete the dev branch and the dev site directory.
- **Server resources** — Claude Code CLI needs Node.js and sufficient memory. Monitor server load during builds.
