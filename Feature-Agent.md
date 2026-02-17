**Status:** Idea | **Priority:** High

_Full name: Feature Builder Agent. Previously "Roadmap Automation"._

A Claude Code agent that runs **on the deployment server** (`brennan.games`) and takes approved features from the roadmap, implementing them one at a time — creating dev branches, building the feature, deploying to a live dev site, and submitting for user testing.

**Setup & Implementation Plan:** [[Feature Agent Setup]]

## Workflow

1. **Scan the roadmap** — pull latest wiki, parse all feature pages for `Approved: Yes` status
2. **Select the next feature** — pick the highest-priority approved item whose dependencies are all `Done`
3. **Update wiki status** — set the feature page to `**Status:** In Development` and commit/push the wiki
4. **Create a dev branch** — branch from `main` as `dev/<feature-slug>`
5. **Implement the feature** — read the wiki plan page as context, write code, run tests
6. **Deploy to dev site** — deploy the branch to `brennan.games/chess/dev/<feature-name>/` for live testing
7. **Submit for user approval** — update the wiki page to `**Status:** Testing`, add a link to the dev site, notify the user
8. **Move to next feature** — once submitted, the agent is free to find the next approved feature with all dependencies met
9. **If no features available** — notify the user and stop (no idle waiting that consumes Claude credits)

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

The agent runs directly on `brennan.games`, so deployment is a local file copy — no SSH or remote deploy needed.
- **URL pattern:** `brennan.games/chess/dev/<feature-name>/`
- Built and copied locally on the server to `/var/www/chess/dev/<feature-slug>/`
- Allows the user to test the feature in isolation before merging

## How It Differs from Roadmap Agent

| | Feature Agent | Roadmap Agent |
|---|---|---|
| **Role** | Builder — *implements* the feature | Strategist — decides *what* to build and *when* |
| **Trigger** | Runs when approved features are available | Monitors roadmap continuously |
| **Output** | Code changes, dev deployments, PRs | Prioritized queue, updated statuses |
| **Scope** | One feature at a time | All features across the roadmap |

## Known Issues
- **Building on live server may crash the site** — even when working on a separate dev branch and the client app isn't live in the dev folder, build processes (e.g. `npm run build`, file copies) can affect the live server. Needs a sandboxed build environment or a separate build server.

## Dependencies
- [[Roadmap Agent]] — provides approved, prioritized features
- Wiki pages with structured Status/Priority/Approved fields
- Claude Code CLI installed on `brennan.games`
- Write access to `/var/www/chess/dev/` on the server

## Files Likely Affected
- `.github/workflows/feature-builder.yml` — GitHub Action workflow (optional, for automation)
- `CLAUDE.md` — agent instructions for Claude Code CLI
- Wiki pages — status updates as features progress
