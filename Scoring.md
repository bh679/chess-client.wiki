[[Home]] · Scoring

# Scoring

The **Score** field on the GitHub Project board auto-ranks features by surfacing high-impact, low-effort items that are furthest along in the pipeline and that unlock the most downstream work.

## Formula

```
Score = (Priority × 2) + Time Estimate + Complexity + Status Bonus + Dependency Bonus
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
| Merge Approved | +5 |
| Done | Score = 0 |

### Dependency Bonus

The dependency bonus rewards items that are **blocking other work**. It is calculated **recursively** — if other items depend on this item (directly or indirectly), the bonus equals the **sum of the base scores** of all transitive dependants.

- **Base score** = `(Priority × 2) + Time + Complexity + Status Bonus` (the score _without_ the dependency bonus)
- **Recursive**: if C depends on B, and B depends on A, then A gets bonus from both B and C
- Each dependant is counted only once (cycle-safe, no double-counting)
- Done and skipped items do not contribute to the bonus
- Items with no dependants get a bonus of **0**

#### Example

Roadmap Agent (base 15) is depended on by Dev Agent (base 18). Dev Agent is in turn depended on by nearly every feature item. Recursively, Roadmap Agent picks up the bonus from Dev Agent AND all of Dev Agent's dependants — making it the highest-scored item because it's the ultimate bottleneck.

Board Analysis (base 13) is depended on by Evaluation Bar (6), Post-Game Summary (10), and Analysis Review (13). Dependency bonus = 29, final score = **42**.

## Range

- **0** — Done items (no longer need prioritization)
- **4+** — Active items (higher = build first; no upper cap)

## How It Works

- Priority is **double-weighted** (×2) because it reflects the user's intent for what matters most
- Time Estimate rewards **shorter tasks** — quick wins score higher
- Complexity rewards **easier tasks** — simpler items are more likely to succeed and ship fast
- Status Bonus gives a **small boost** to items further along in the pipeline, preventing them from being deprioritized by newer items
- Dependency Bonus surfaces **bottleneck items** — features that many other features depend on score higher, ensuring they get built first to unlock downstream work

Together, these factors surface items that are high-priority, quick to build, easy to implement, already in progress, and unlock the most other work.

## How It Updates

The Score is recalculated by the `update-scores.yml` GitHub Action (in the `bh679/Chess` repo). The action runs a bash script (`.github/scripts/update-scores.sh`) in three passes:

1. **Pass 1 — Base scores:** Fetches all project items via GraphQL. Reads Priority, Time Estimate, Complexity, Status, and Dependencies fields. Calculates base scores.
2. **Pass 2 — Dependency bonuses (recursive):** Builds a direct dependants map, then for each item, recursively collects all transitive dependants. Sums their base scores as the dependency bonus. Uses a visited set to prevent cycles and double-counting.
3. **Pass 3 — Write final scores:** Adds base + dependency bonus. Only updates items whose score has actually changed. Skips items missing any required input fields.

### Triggers

The action runs automatically on:
- **`workflow_dispatch`** — manual "Run workflow" button in the Actions UI
- **`repository_dispatch`** (type: `recalculate-scores`) — triggered via API or CLI
- **`issues: [edited, labeled]`** — fires when issues are changed (often accompanies project field edits)

### Triggering Manually

After changing any item's Priority, Time Estimate, Complexity, Status, or Dependencies, trigger a recalculation:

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
- **Dependencies** are now factored directly into the Score via the dependency bonus — items blocking the most work rank highest

## Token Requirement

The GitHub Action requires a **Classic PAT** with `project` and `repo` scopes, stored as the `PROJECT_PAT` repository secret. The default `GITHUB_TOKEN` cannot access user-level projects.
