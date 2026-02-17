# Scoring

The **Score** field on the GitHub Project board auto-ranks features by surfacing high-impact, low-effort items that are furthest along in the pipeline.

## Formula

```
Score = (Priority × 2) + Time Estimate + Complexity + Status Bonus
```

Items with Status **Done** get **Score = 0** (they no longer need to be prioritized).

## Point Values

| Priority | Points | | Time Estimate | Points | | Complexity | Points |
|---|---|---|---|---|---|---|---|
| High | 5 ×2 = **10** | | 1-2 hours | **5** | | Trivial | **5** |
| Medium | 3 ×2 = **6** | | 3-5 hours | **4** | | Easy | **4** |
| Low | 1 ×2 = **2** | | 1 day | **3** | | Medium | **3** |
| | | | 2-3 days | **2** | | Hard | **2** |
| | | | 1 week+ | **1** | | Complex | **1** |

### Status Bonus

| Status | Bonus |
|---|---|
| Idea | +0 |
| Planned | +1 |
| Approved | +2 |
| In Development | +3 |
| Testing | +4 |
| Done | Score = 0 |

## Range

- **0** — Done items (no longer need prioritization)
- **4–24** — Active items (higher = build first)

## How It Works

- Priority is **double-weighted** (×2) because it reflects the user's intent for what matters most
- Time Estimate rewards **shorter tasks** — quick wins score higher
- Complexity rewards **easier tasks** — simpler items are more likely to succeed and ship fast
- Status Bonus gives a **small boost** to items further along in the pipeline, preventing them from being deprioritized by newer items

Together, these factors surface items that are high-priority, quick to build, easy to implement, and already in progress.

## How It Updates

The Score is recalculated by the `update-scores.yml` GitHub Action (in the `bh679/Chess` repo). The action runs a bash script (`.github/scripts/update-scores.sh`) that:

1. Fetches all project items via GraphQL
2. Reads each item's Priority, Time Estimate, Complexity, and Status fields
3. Maps field values to point values
4. Calculates the score using the formula
5. Only updates items whose score has actually changed
6. Skips items missing any of the three input fields (Priority, Time Estimate, Complexity)

### Triggers

The action runs automatically on:
- **`workflow_dispatch`** — manual "Run workflow" button in the Actions UI
- **`repository_dispatch`** (type: `recalculate-scores`) — triggered via API or CLI
- **`issues: [edited, labeled]`** — fires when issues are changed (often accompanies project field edits)

### Triggering Manually

After changing any item's Priority, Time Estimate, Complexity, or Status, trigger a recalculation:

```bash
gh workflow run update-scores.yml --repo bh679/Chess
```

Or via API:
```bash
gh api repos/bh679/Chess/dispatches -f event_type=recalculate-scores
```

## Rules

- **NEVER set the Score field manually** — it is always overwritten by the GitHub Action
- **Always trigger score recalculation** after adding or editing project items
- The [[Roadmap Agent]] uses Score as the **primary ranking signal** when prioritizing the roadmap
- **Dependencies** act as a secondary filter — a high-score item can't be built if its dependencies aren't done

## Token Requirement

The GitHub Action requires a **Classic PAT** with `project` and `repo` scopes, stored as the `PROJECT_PAT` repository secret. The default `GITHUB_TOKEN` cannot access user-level projects.
