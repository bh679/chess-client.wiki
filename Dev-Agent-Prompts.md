[[Home]] · [[Agents]] · [[Dev Agent]] · Dev Agent Prompts

**Status:** Idea | **Priority:** High

Standard prompts, rules, and conventions that the Dev Agent (and any future agents) must follow when working on the Chess project.

These should be included in the `CLAUDE.md` of every repo, or provided as system instructions.

---

## Versioning

All repos use **V.MM.PPPP** format:

| Segment | Name | Who changes it | When it changes |
|---|---|---|---|
| **V** | Version | User only | User manually bumps for major milestones |
| **MM** | Major | Agent | Incremented with every feature merge into `main`. Resets PPPP to `0000`. |
| **PPPP** | Patch | Agent | Incremented with every commit. Resets to `0000` when MM is bumped. |

### Examples
```
1.00.0000  — initial release (user set V=1)
1.00.0001  — first commit (patch)
1.00.0002  — second commit (patch)
1.00.0003  — third commit (patch)
1.01.0000  — feature merged into main (major bump, patch reset)
1.01.0001  — next commit after merge
1.01.0002  — another commit
1.02.0000  — next feature merged
2.00.0000  — user bumps version for a major milestone
```

### Rules
- **Every commit must bump the patch number.** No exceptions.
- **Every feature merge into `main` must bump the major number** and reset patch to `0000`.
- **Only the user changes V.** Agents must never change the version number (first segment).
- Store the version in:
  - `bh679/Chess` — add a `version` field to a `package.json` (create one if it doesn't exist) and display it in the UI footer or settings panel
  - `bh679/chess-api` — `package.json` version field (currently `1.0.0`, migrate to new format)
- Read the current version from `package.json` before committing, increment the appropriate segment, write it back, and include the updated file in the commit.

---

## Commit Messages

Every commit must have a clear, descriptive message. Follow these conventions:

### Format
```
<type>: <short description>

<optional body — what and why, not how>
```

### Types
| Type | When to use |
|---|---|
| `feat` | New feature or functionality |
| `fix` | Bug fix |
| `refactor` | Code restructure with no behavior change |
| `style` | Formatting, whitespace, missing semicolons |
| `docs` | Documentation changes |
| `test` | Adding or updating tests |
| `chore` | Build process, dependencies, tooling |
| `version` | Version bump only (merge commits) |

### Examples
```
feat: add filter bar to game browser

Adds dropdown filters for completion status, winner, and player type.
Filtering is client-side using existing game data from the API.
```

```
fix: prevent crash when API returns empty game list
```

```
version: bump to 1.02.0000 for Game Review Filters merge
```

### Rules
- **First line under 72 characters**
- **Use imperative mood** — "add filter" not "added filter" or "adds filter"
- **Body is optional** but encouraged for non-trivial changes
- **Reference the wiki page** for feature work: `See: [[Game Review Filters]]`
- **Never use generic messages** like "update", "fix stuff", "changes", "WIP"

---

## README Updates

When a **major version bump** happens (MM increments on feature merge):

1. Update the README.md in the affected repo(s)
2. Add or update the relevant section under `## Features` to describe the new feature
3. Keep the same style and tone as existing README content
4. If the feature adds new files, update `## Project Structure`
5. If the feature adds new dependencies, update `## Dependencies`

### What to update
- **Feature description** — add a bullet or section describing what was added
- **Project structure** — if new files were created
- **Dependencies** — if new libraries or services are needed
- **Getting started** — if setup steps changed

### Rules
- Don't rewrite the entire README — only add/update the relevant parts
- Match the existing formatting and heading style
- Keep descriptions concise — one line per feature point

---

## Summary Prompt Block

Copy this into `CLAUDE.md` for any repo:

```markdown
## Commit & Versioning Rules

- **Version format:** V.MM.PPPP (Version.Major.Patch)
  - V = user only. Never change this.
  - MM = bump on every feature merge to main. Resets PPPP.
  - PPPP = bump on every commit. Resets when MM bumps.
- Read current version from `package.json`, bump appropriately, write back, include in commit.
- **Commit messages:** `<type>: <short description>` — types: feat, fix, refactor, style, docs, test, chore, version
- First line under 72 chars, imperative mood, no generic messages.
- **On major bump (feature merge):** update README.md — add feature to Features section, update Project Structure and Dependencies if changed.
- See [[Dev Agent Prompts]] for full details.
```
