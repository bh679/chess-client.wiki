**Status:** Idea | **Priority:** High

Set up GitHub Actions so that creating a new issue automatically triggers a Claude CLI instance to start working on it in a new dev branch and dev folder.

## Concept
- When a new issue is created (or labeled with a specific tag like `auto-implement`), a GitHub Action fires
- The Action creates a dev branch, starts a Claude Code CLI session with the issue description as the prompt
- Claude works on the implementation and opens a PR when done

## Implementation Approach
- **GitHub Action workflow** triggered on `issues.opened` or `issues.labeled`
- Workflow steps:
  1. Parse issue title and body for task description
  2. Create branch `dev/issue-<number>-<slug>`
  3. Run `claude` CLI with the issue context as prompt
  4. Claude makes changes, commits to the branch
  5. Open a PR linking back to the issue
- Use `anthropic/claude-code-action` or custom setup

## Considerations
- **Security:** Only trigger on issues from trusted authors or with specific labels
- **Cost management:** Set token/time limits on Claude CLI runs
- **Review process:** Auto-PRs still need human review before merge
- **Scope limits:** Some issues are too large for a single CLI session
- Could integrate with [[Roadmap Management Agent]] for prioritized work

## Files Likely Affected
- `.github/workflows/issue-claude.yml` — new workflow
- `.github/ISSUE_TEMPLATE/` — optional template with structured fields for Claude