[[Home]] · [[Features]] · Deployment Status Page

# Feature: Deployment Status Page

**Status:** Implemented | **Module:** `deploying.html`, `deploy.php`, `css/deploy.css` | **Category:** Deployment

## Overview

A standalone deployment status page that shows real-time deployment progress when the game is being deployed. Instead of users seeing a broken or partially-loaded page during deployments, they are redirected to a chess-themed loading page that displays step-by-step progress, elapsed time, and deployment history.

## User-Facing Behaviour

- When visiting the game during an active deployment, users are automatically redirected to the deployment status page
- The status page shows the current deployment step with a progress list (checkmarks for completed steps, spinner for active step)
- An elapsed time counter updates every second
- A "Deployment History" section (expandable) shows the last 10 deployments with target, date, and duration
- When deployment completes, a "Deployment Complete" screen appears with a 3-second countdown before auto-redirecting back to the game
- If the server is restarting during deployment, a "Server restarting..." banner appears while the page continues polling
- Visiting `deploying.html` when no deployment is active shows a "No Active Deployment" page with a "Go to Chess" button

## Technical Details

### Architecture

```
User visits /chess/ → index.html inline script → fetches deploy-status.json
                         ↓ (if deploying)              ↓ (if not deploying)
                   redirect to deploying.html     load game normally (app.js)
                         ↓
              deploying.html polls deploy-status.json every 2s
                         ↓ (when complete)
              auto-redirect to /chess/
```

### File: `deploying.html`

Self-contained HTML page with no dependency on the game's app.js or modules. Includes all JavaScript inline.

| Component | Purpose |
|-----------|---------|
| Polling loop | Fetches `deploy-status.json` every 2 seconds with cache-busting |
| Step renderer | Displays steps with checkmark/spinner/bullet icons and timestamps |
| Elapsed timer | Updates every second based on `startedAt` timestamp |
| History renderer | Shows past deployments in an expandable `<details>` section |
| Auto-redirect | 3-second countdown after deployment completes, then redirects to `./` |
| Reconnection handler | Shows banner when fetch fails (server restarting), keeps polling |

### File: `deploy.php`

Rewritten to run deployment steps individually instead of calling `deploy-run.sh` as a single command. Writes `deploy-status.json` at each step for real-time progress.

| Step Key | Display Name | When |
|----------|-------------|------|
| `starting` | Starting deployment | deploy.php begins |
| `checking-version` | Checking version compatibility | client-only deploy |
| `pulling-server` | Pulling server code | server/both deploy |
| `installing-deps` | Installing dependencies | server/both deploy |
| `restarting-server` | Restarting server | server/both deploy |
| `pulling-client` | Pulling client code | all deploys |
| `complete` | Deployment complete | all deploys |

### File: `css/deploy.css`

Dark-themed styles with CSS custom properties. Responsive layout for mobile (375px+) and desktop.

### `deploy-status.json` Format

```json
{
  "deploying": true,
  "target": "server",
  "startedAt": "2026-03-09T10:00:00Z",
  "currentStep": "installing-deps",
  "steps": [
    { "name": "starting", "time": "2026-03-09T10:00:00Z", "status": "done" },
    { "name": "pulling-server", "time": "2026-03-09T10:00:01Z", "status": "done" },
    { "name": "installing-deps", "time": "2026-03-09T10:00:05Z", "status": "active" }
  ],
  "history": [
    {
      "target": "client",
      "startedAt": "2026-03-08T15:30:00Z",
      "completedAt": "2026-03-08T15:30:12Z",
      "duration": 12,
      "status": "success"
    }
  ]
}
```

## Deployment Process Requirements

The deployment status page depends on `deploy.php` being able to:

1. **Write files** to the chess-client directory (`/opt/bitnami/apache/htdocs/chess/deploy-status.json`) — the Apache user must have write permission
2. **Run individual deployment commands** via `sudo -u bitnami` — the sudoers configuration must allow the Apache user to run `bash -c "cd ... && git pull"`, `bash -c "cd ... && npm install"`, and `bash -c "pm2 restart chess-api"` as bitnami
3. **Read package.json files** from both repos for version compatibility checking

### Changes from previous deploy.php

The previous `deploy.php` called `deploy-run.sh` as a single command via `shell_exec()`. The new version:
- Replaces `shell_exec()` with individual `exec()` calls for each step
- No longer calls `deploy-run.sh` — runs each command directly
- Writes `deploy-status.json` between steps for real-time progress
- Maintains deployment history (last 10 entries)
- Returns the same JSON response format (backwards-compatible with GitHub Actions)

### Sudoers requirement

The existing sudoers rule allowing the Apache user to run `deploy-run.sh` may need to be broadened to allow the individual commands. Specifically:

```
# Example sudoers addition (adjust paths as needed):
www-data ALL=(bitnami) NOPASSWD: /bin/bash -c cd /home/bitnami/server/chess-api && *
www-data ALL=(bitnami) NOPASSWD: /bin/bash -c cd /opt/bitnami/apache/htdocs/chess && *
www-data ALL=(bitnami) NOPASSWD: /usr/bin/pm2 restart chess-api
```

If the sudoers configuration only allows running `deploy-run.sh`, the deploy.php changes will fail. In that case, either:
1. **Update sudoers** to allow the individual commands, OR
2. **Keep deploy-run.sh** and modify it to write status updates to `deploy-status.json` at each step, then revert deploy.php to call deploy-run.sh (the simpler approach if sudoers can't be changed)

### Fallback: If deploy.php changes can't run on the server

If the new deploy.php doesn't work on production (e.g., sudoers restrictions), the fallback is:
1. Revert deploy.php to the original (calling deploy-run.sh)
2. Add status file writing to deploy-run.sh directly
3. The deploying.html and index.html changes will still work — they only depend on deploy-status.json existing

## Screenshots

![Active deployment with 3 steps progressing](images/deployment-page-active.png)
*Active server deployment showing "Starting deployment" and "Pulling server code" complete, "Installing dependencies" in progress.*

![Deployment complete screen](images/deployment-page-complete.png)
*Deployment complete screen with checkmark and redirect countdown.*

![No active deployment](images/deployment-page-idle.png)
*Idle state when visiting deploying.html with no active deployment.*

![Mobile view](images/deployment-page-mobile.png)
*Responsive mobile layout (375px viewport).*

## Configuration

| Setting | Value | Location |
|---------|-------|----------|
| Poll interval | 2 seconds | `deploying.html` (POLL_INTERVAL constant) |
| Redirect delay | 3 seconds | `deploying.html` (REDIRECT_DELAY constant) |
| Max history entries | 10 | `deploy.php` ($maxHistory variable) |
| Status file | `deploy-status.json` | `deploy.php` ($statusFile variable) |

## Integration

| Module | Interaction |
|--------|-------------|
| `index.html` | Inline script checks deploy-status.json on page load; redirects to deploying.html if deploying |
| `deploy.php` | Writes deploy-status.json at each deployment step |
| GitHub Actions | deploy.yml workflows call deploy.php — response format is backwards-compatible |
| Apache | Serves deploy-status.json as a static file (no API endpoint needed) |
