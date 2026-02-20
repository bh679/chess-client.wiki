[[Home]] · Archiving

# Archiving

The `archive/` directory inside the chess client holds snapshots of the project at meaningful milestones. Each snapshot is a plain file copy — not a git branch — intended as a human-readable, deployable reference of the project at a point in time.

## Naming Convention

```
YYYY-MM-DD-<VersionName>
```

- **Date** — ISO 8601 date the snapshot was taken (`YYYY-MM-DD`)
- **VersionName** — short PascalCase label describing the milestone (e.g. `Analysis`, `Chess960`, `AI`)

Examples:
```
archive/2026-02-15-Chess960
archive/2026-02-16-AI
archive/2026-02-20-Analysis
```

## What to Include

Copy the following from the project root:

| Path | Notes |
|---|---|
| `css/` | All stylesheets |
| `js/` | All JS modules |
| `img/` | Piece art and sprites |
| `index.html` | Main entry point |
| `README.md` | Project readme |
| `LICENSE.md` | License file |
| `plans/` | Feature plans (if present) |
| `dev-mode-on.html` / `dev-mode-off.html` | Dev helpers (if present) |

**Do not include:**
- `.claude/` — contains symlinks that cause infinite recursion
- `archive/` — avoid nesting archives inside themselves
- `.git/` — git history is not part of the snapshot

## How to Archive

```bash
DEST=/opt/bitnami/apache/htdocs/chess/archive/YYYY-MM-DD-VersionName
mkdir -p "$DEST"
cp -r css js img plans index.html README.md LICENSE.md \
      dev-mode-on.html dev-mode-off.html "$DEST/"
```

Or using `rsync` if available:

```bash
rsync -a --exclude='.claude' --exclude='archive' \
  /opt/bitnami/apache/htdocs/chess/ \
  /opt/bitnami/apache/htdocs/chess/archive/YYYY-MM-DD-VersionName/
```

## When to Archive

Archive before or after a significant feature lands on `main` — typically when a new version name is appropriate. Version names are informal and descriptive, not tied to the `V.MM.PPPP` version number.

## Existing Archives

| Archive | Date | Notes |
|---|---|---|
| `2026-02-15-Chess960` | 2026-02-15 | Chess960 variant support |
| `2026-02-16-AI` | 2026-02-16 | AI engine integration |
| `2026-02-20-Analysis` | 2026-02-20 | Board analysis, eval bar, arrow overlays |
