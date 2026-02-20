# Wiki Editor

You are editing the Chess project wiki. This wiki contains documentation for the Chess project's features, roadmap, and architecture.

> **For feature development sessions**, open from `/Projects/Chess/` — see the Product Engineer CLAUDE.md there.

## Wiki Repositories

- **Chess Wiki** — this repo (`./`, from https://github.com/bh679/Chess.wiki.git). Covers project-wide concerns, client-side features, and the roadmap.
- **chess-api Wiki** — `../chess-api-wiki/` (from https://github.com/bh679/chess-api.wiki.git). Covers server-side features, API design, database schema, and backend architecture.

## Conventions

### Breadcrumbs
Every page starts with a breadcrumb trail. The final element is the current page name (unlinked):

    [[Home]] · [[Features]] · Feature Name

### Wiki Links
Use `[[wiki links]]` to connect related pages. Link format: `[[Page-Name]]` (use hyphens for spaces in the filename).

### Committing Changes
After updating any wiki page:

    git pull origin master
    git add -A
    git commit -m "Wiki: <brief description>"
    git push origin master

## Templates

### Feature Documentation Template

When a feature is implemented and merged, document it in the appropriate Features wiki. Add it to `Features.md` and create a page:

    [[Home]] · [[Features]] · <Feature Name>

    # Feature: <Name>

    **Status:** Implemented | **Module:** `<primary file(s)>` | **Category:** <category>

    ## Overview

    <1-3 sentence description of what this feature does and why it exists.>

    ## User-Facing Behaviour

    <Bullet list of what the user sees and can do. Focus on observable behaviour, not implementation.>

    ## Technical Details

    ### File: `<primary file>`

    <Key classes, methods, and their purposes. Use tables for clarity.>

    ## Screenshots

    *(For front-end features only — omit this section for backend-only changes.)*

    ![<Description of screenshot>](images/<feature-slug>-<step>.png)

    <Brief caption explaining what the screenshot shows.>

    *(Copy final Playwright screenshots from `test-results/` into `./images/` and reference them here.
    Use descriptive filenames: `<feature-slug>-default.png`, `<feature-slug>-active.png`, etc.)*

    ## Configuration

    <Settings, defaults, and storage locations. Use a table if multiple settings.>

    ## Integration

    <Which other modules this feature interacts with and how.>

### Roadmap Feature Page Template

    [[Home]] · [[Roadmap]] · <Feature Name>

    **Status:** Idea | **Priority:** Medium
    **Roadmap:** [[Roadmap]] | **Parent:** —

    <Short description of the feature>

## Key Pages

- `Home.md` — wiki landing page
- `Features.md` — index of all implemented features
- `Roadmap.md` — project roadmap with all planned features
- `Scoring.md` — how feature scores are calculated
