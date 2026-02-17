**Status:** Idea | **Priority:** High

_Full name: Dev Agent. Previously "Feature Agent", "Feature Builder Agent", "Roadmap Automation"._

A Claude Code agent that runs **on the deployment server** (`brennan.games`) and takes approved features from the roadmap, implementing them one at a time. Features may span multiple repositories — the agent coordinates across all affected repos, creating matching dev branches, building the feature, deploying to a live dev site, and submitting for user testing.

The Dev Agent and Issue-Triggered Claude CLI may be the same agent — both implement features via Claude Code CLI, just triggered differently (scheduled scan vs. GitHub Action on issue events via `claude-code-action`).

**Setup & Implementation Plan:** [[Dev Agent Setup]]

## Repositories

The agent works across these repos as needed per feature:

| Repo | Purpose | Deploy method |
|---|---|---|
| `bh679/Chess` | Client — static HTML/CSS/JS | Copy files to `/var/www/chess/dev/<slug>/` |
| `bh679/chess-api` | Server — Express + SQLite REST API | `npm install` + `pm2 restart` |
| `bh679/Chess.wiki` | Wiki — roadmap tracking | `git pull` / `git push` |

Each feature's wiki page has a `## Repos Affected` section listing which repos need changes. Client-only features touch only `Chess`. Cross-repo features (e.g. multiplayer, user accounts) touch both.

## Workflow

1. **Scan the roadmap** — pull latest wiki, parse all feature pages for `Approved: Yes` status
2. **Select the next feature** — pick the highest-priority approved item whose dependencies are all `Done`
3. **Update wiki status** — set the feature page to `**Status:** In Development` and commit/push the wiki
4. **Pull all affected repos** — read the `## Repos Affected` section, `git pull` each listed repo
5. **Create matching dev branches** — `dev/<feature-slug>` in every affected repo
6. **Implement the feature** — server changes first (new endpoints), then client changes (consume them). Read the wiki plan page as context, write code, run tests
7. **Deploy to dev site** — client: copy to `/var/www/chess/dev/<slug>/`. Server: install deps + restart dev API process
8. **Submit for user approval** — update wiki to `**Status:** Testing`, add dev site link, push all dev branches, open **linked PRs** in each affected repo (each PR references the others)
9. **Move to next feature** — once submitted, find the next approved feature with all dependencies met
10. **If no features available** — notify the user and stop (no idle waiting that consumes Claude credits)

## Status Lifecycle (Builder perspective)

```
Approved → In Development (agent picks it up, creates branch)
         → Testing (code complete, deployed to dev site, awaiting user testing)
         → Done (user approves, merged to main)
```

## Feature Selection Logic

The agent selects the next feature by:
1. Parsing all wiki feature pages for status and priority
2. Filtering for `Approved: Yes` features only
3. Checking dependencies — all `[[wiki linked]]` dependencies must have Status: `Done`
4. Sorting remaining candidates by priority (High > Medium > Low)
5. Picking the top item

If no features have all dependencies met, the agent notifies the user and exits.

## Dev Site Deployment

The agent runs directly on `brennan.games`, so deployment is local — no SSH or remote deploy needed.

**Client (Chess):**
- Copy files to `/var/www/chess/dev/<feature-slug>/`
- Live at: `brennan.games/chess/dev/<feature-slug>/`

**Server (chess-api):**
- `cd chess-api && npm install`
- Run dev instance on a separate port: `PORT=<dev-port> pm2 start index.js --name "chess-api-dev-<slug>"`
- Dev client configured to point at the dev API port

**Single-repo features** only deploy the affected component. **Cross-repo features** deploy both.

## How It Differs from Roadmap Agent

| | Dev Agent | Roadmap Agent |
|---|---|---|
| **Role** | Builder — *implements* the feature | Strategist — decides *what* to build and *when* |
| **Trigger** | Runs when approved features are available (scan or issue event) | Monitors roadmap continuously |
| **Output** | Code changes, dev deployments, linked PRs across repos | Prioritized queue, updated statuses |
| **Scope** | One feature at a time, across one or more repos | All features across the roadmap |

## Known Issues
- **Building on live server may crash the site** — even when working on a separate dev branch and the client app isn't live in the dev folder, build processes (e.g. `npm run build`, file copies) can affect the live server. Needs a sandboxed build environment or a separate build server.

## Dependencies
- [[Roadmap Agent]] — provides approved, prioritized features
- Wiki pages with structured Status/Priority/Approved fields and `## Repos Affected` sections
- Claude Code CLI installed on `brennan.games`
- Both repos cloned on server: `Chess/` and `chess-api/`
- Write access to `/var/www/chess/dev/` on the server
- `pm2` installed for managing API dev processes

## Files Likely Affected
- `.github/workflows/claude.yml` — Claude Code GitHub Action (auto-triggers on issues)
- `CLAUDE.md` — agent instructions for Claude Code CLI
- Wiki pages — status updates as features progress
