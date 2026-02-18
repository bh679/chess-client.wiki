[[Home]] · [[Agents]] · [[Roadmap Agent]] · Roadmap Agent Setup

# Roadmap Agent Setup

Instructions for setting up a Claude Code instance to act as the [[Roadmap Agent]] — managing the project roadmap, triaging feature requests, and coordinating implementation.

## Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated
- GitHub CLI (`gh`) installed and authenticated with `project` scope
- Git access to both the [main repo](https://github.com/bh679/Chess) and the [wiki repo](https://github.com/bh679/Chess/wiki)
- The wiki cloned locally:
  ```bash
  git clone https://github.com/bh679/Chess.wiki.git
  ```

## Claude Code Configuration

### CLAUDE.md Instructions

The agent's instructions live in [[CLAUDE]] (`CLAUDE.md` in the wiki repo root). Claude Code automatically reads this file when started in the wiki directory.

See [[CLAUDE]] for the full agent instructions including responsibilities, templates, rules, and status lifecycle.

## Running the Agent

### Interactive Mode

Run Claude Code in the project directory with the wiki cloned:

```bash
cd /path/to/Chess
git clone https://github.com/bh679/Chess.wiki.git Wiki
claude
```

Then prompt it with tasks like:
- "I'd like to add a live spectating feature — create a plan for it"
- "Prioritize the roadmap based on current statuses and dependencies"
- "Create an implementation plan for the Live Spectating feature"
- "Update the status of Local-First Game Persistence to In Progress"
- "What's the next feature I should approve?"

### Automated via GitHub Actions

See [[Dev Agent]] for CI/CD integration patterns that complement this agent.

## Status Field Parsing

See [[CLAUDE]] for the full status field parsing details, status lifecycle, and valid values.
