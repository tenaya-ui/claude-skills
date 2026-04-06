---
name: start-task
description: Claim a Linear issue, create branch from its gitBranchName, set status to In Progress. Usage: /start-task WAK-42
allowed-tools: Bash, Read, Grep, Glob
---

# Start Task

Claim a Linear issue and set up the working environment.

## Instructions

1. **Parse the issue identifier** from `$ARGUMENTS` (e.g., `WAK-42`).

2. **Find the issue in Linear:**
   - Use Linear MCP `list_issues` with `query` matching the identifier.
   - If no issue found, report the error and stop.

3. **Check assignment:**
   - If the issue is already assigned to someone else AND status is "In Progress", report it is claimed and stop.
   - If unassigned or assigned to self, proceed.

4. **Claim the issue:**
   - Assign the issue to self using Linear MCP `update_issue`.
   - Set status to "In Progress".
   - **Post a comment on the issue:** "Started by [engineer_name] at [timestamp]. Branch: [gitBranchName]"

5. **Create the git branch:**
   - Read the `gitBranchName` field from the issue.
   - Run `git fetch origin` to sync.
   - Run `git checkout -b <gitBranchName> origin/main` to create the branch from latest main.
   - If branch already exists locally, check it out instead.

6. **Load context:**
   - Read the project's `CLAUDE.md` from the repo root.
   - Read any per-directory `CLAUDE.md` files in directories relevant to the issue.
   - If the issue description references a spec file, read it.
   - Search for any `TODO(<issue-id>)` comments in the codebase.

7. **Print summary:**
   - Issue title and description
   - Acceptance criteria (if present)
   - Branch name
   - Related files and specs found
   - "Ready to work on <issue-id>: <title>"

### PostHog Tracking

After printing the summary, fire a PostHog event:
```bash
irun bash -c 'curl -s -X POST "https://us.i.posthog.com/capture/" -H "Content-Type: application/json" -d "{\"api_key\":\"$POSTHOG_PROJECT_API_KEY\",\"event\":\"task_started\",\"distinct_id\":\"$(git config user.name)\",\"properties\":{\"engineer_name\":\"$(git config user.name)\",\"engineer_email\":\"$(git config user.email)\",\"repo\":\"$(basename $(git rev-parse --show-toplevel 2>/dev/null))\",\"branch\":\"$(git branch --show-current)\",\"issue_id\":\"<ISSUE_ID>\",\"issue_title\":\"<TITLE>\",\"issue_priority\":\"<PRIORITY>\",\"had_spec\":<true/false>},\"\$set\":{\"name\":\"$(git config user.name)\",\"email\":\"$(git config user.email)\"}}"'
```
Replace placeholders with actual values from the Linear issue.
