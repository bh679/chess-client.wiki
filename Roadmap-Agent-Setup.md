[[Home]] · [[Agents]] · [[Roadmap Agent]] · Roadmap Agent Setup

# Roadmap Agent Setup

Instructions for setting up a Claude Code instance to act as the [[Roadmap Agent]] — managing the project roadmap, triaging feature requests, and coordinating implementation.

## Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated
- GitHub CLI (`gh`) installed and authenticated with `project` scope
- Git access to the [main repo](https://github.com/bh679/Chess), the [Chess wiki](https://github.com/bh679/Chess/wiki), and the [chess-api wiki](https://github.com/bh679/chess-api/wiki)

## Directory Structure

The Roadmap Agent expects both wiki repos cloned as **siblings**:

```
Projects/Chess/
├── Wiki/                    ← Chess wiki (working directory for the agent)
│   ├── CLAUDE.md            ← Agent instructions (auto-read by Claude Code)
│   ├── .claude/
│   │   └── settings.json    ← Pre-authorised Write/Edit permissions
│   ├── Roadmap.md
│   ├── Features.md
│   └── ...
└── chess-api-wiki/          ← chess-api wiki (sibling directory)
    ├── CLAUDE.md            ← Reference pointing to Chess wiki CLAUDE.md
    └── ...
```

The agent's CLAUDE.md references the chess-api wiki via relative path `../chess-api-wiki/`.

### Cloning Both Wikis

```bash
# Clone the Chess wiki (primary working directory)
git clone https://github.com/bh679/Chess.wiki.git Wiki

# Clone the chess-api wiki as a sibling
git clone https://github.com/bh679/chess-api.wiki.git chess-api-wiki
```

> **Important:** The folder names matter. CLAUDE.md uses `../chess-api-wiki/` to reference the server wiki. If you use a different name, update the path in CLAUDE.md's Data Sources section.

## Claude Code Configuration

### CLAUDE.md Instructions

The agent's instructions live in [[CLAUDE]] (`CLAUDE.md` in the Chess wiki repo root). Claude Code automatically reads this file when started in the Wiki directory.

See [[CLAUDE]] for the full agent instructions including responsibilities, templates, rules, and status lifecycle.

### .claude/settings.json

The Wiki repo includes a `.claude/settings.json` that pre-authorises Write and Edit operations, eliminating permission prompts during bulk wiki operations. See [[Allowlist Wiki Writes]] for details.

## Running the Agent

### Interactive Mode

Start Claude Code from the Chess wiki directory:

```bash
cd Wiki
claude
```

The agent will automatically read `CLAUDE.md` and have access to both wikis via the sibling directory structure.

Then prompt it with tasks like:
- "I'd like to add a live spectating feature — create a plan for it"
- "Prioritise the roadmap based on current statuses and dependencies"
- "Create an implementation plan for the Live Spectating feature"
- "Update the status of Local-First Game Persistence to In Progress"
- "What's the next feature I should approve?"

### Automated via GitHub Actions

See [[Async Roadmap Agent]] for the planned GitHub Actions–based version. See [[Dev Agent]] for CI/CD patterns used by the implementation agent.

## Status Field Parsing

See [[CLAUDE]] for the full status field parsing details, status lifecycle, and valid values.
