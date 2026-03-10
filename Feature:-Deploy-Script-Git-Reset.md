[[Home]] · [[Features]] · Deploy Script Git Reset

# Feature: Deploy Script Git Reset

**Status:** Implemented | **Module:** `deploy.php` | **Category:** Deployment

## Overview

Replaces `git pull origin main` with `git fetch origin main && git reset --hard origin/main` in the deploy script. This prevents deployment failures when the production server has uncommitted local changes (e.g. `package.json` modified after `npm install`).

## User-Facing Behaviour

- Deployments succeed even when the production server has local modifications
- No manual intervention needed to resolve "aborting git pull due to local changes" errors

## Technical Details

### File: `deploy.php`

| Location | Change |
|----------|--------|
| Line ~141 — server pull (`/home/bitnami/server/chess-api`) | `git pull origin main` → `git fetch origin main && git reset --hard origin/main` |
| Line ~203 — client pull (`/opt/bitnami/apache/htdocs/chess`) | `git pull origin main` → `git fetch origin main && git reset --hard origin/main` |

`git pull` aborts when the working directory has uncommitted local changes. `git reset --hard` forces the directory to match `origin/main` regardless of local state, so deployments no longer fail due to production drift.

## Integration

Affects both the server pull step (chess-api) and the client pull step (chess-client) in the unified deploy flow.
