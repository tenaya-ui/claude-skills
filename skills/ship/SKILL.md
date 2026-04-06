---
name: ship
description: Full release pipeline. Syncs branch, runs Tier 1 audit, commits, pushes, creates PR, merges. One command to ship.
allowed-tools: Bash, Read, Write, Edit, Grep, Glob, Agent
---

# Ship

Full release pipeline from working code to merged on main.

## Instructions

Execute these phases sequentially. If ANY phase fails, stop immediately and report the failure.

### Phase 1 -- Pre-flight

1. **Identify the engineer:**
   - Run `git config user.name` → this is the `engineer_name` for all tracking.
   - Run `git config user.email` → this is the `engineer_email`.
   - If neither is set, ask: "Who is running this session? I need a name for quality tracking."
2. Run `git status` to check for uncommitted changes.
3. Run `git fetch origin` to sync.
4. Run `git rebase origin/main` to incorporate latest main. If conflicts, stop and report.
5. Identify the current branch name and extract the Linear issue ID (e.g., from the branch name).

### Phase 1b -- Move issue to "In Review"

If a Linear issue ID was found, update it via Linear MCP or API:
- Set status to **"In Review"** (this signals the audit pipeline is running)
- Post comment: "Tier 1 audit starting — [engineer_name] at [timestamp]"

### Phase 2 -- Tier 1 Audit (Swarm)

Run all checks. If any fail, deploy a fix swarm. Loop until clean.

**Step 2a — Run all checks sequentially (scan phase):**

1. **Secrets scan**: `grep -rn "PRIVATE_KEY\|SECRET\|PASSWORD\|API_KEY\|Bearer " --include="*.ts" --include="*.js" --include="*.tsx" --include="*.jsx" src/`
2. **PHI scan**: `grep -rn "patient.*name\|ssn\|date.of.birth\|medical.record" --include="*.ts" --include="*.js" src/`
3. **Type check**: `npx tsc --noEmit --incremental`
4. **Lint**: `npx eslint . --quiet`
5. **Tests**: `npm test`

Collect ALL errors from ALL checks. Do not stop at first failure — gather everything.

**Step 2b — If ANY check failed, deploy fix swarm:**

Launch parallel agents to fix all issues simultaneously. Each agent gets ONE category:

- **Agent 1 (secrets):** If secrets found → remove hardcoded secrets, replace with `process.env.KEY_NAME`, add Infisical comment
- **Agent 2 (PHI):** If PHI found → remove patient data from code/comments/logs, replace with sanitized placeholders
- **Agent 3 (type errors):** If tsc failed → fix all type errors. Read each error, fix the file, verify with `npx tsc --noEmit` on that file
- **Agent 4 (lint errors):** If eslint failed → fix all lint errors. Run `npx eslint --fix .` first for auto-fixable, then manually fix the rest
- **Agent 5 (test failures):** If tests failed → read the failing test output, fix the code (not the test unless the test is wrong)

Launch ALL needed agents simultaneously using `run_in_background: true`. Wait for all to complete.

**Step 2c — Re-run all checks (verify phase):**

After the swarm completes, re-run ALL 5 checks from Step 2a. This is the closed loop.

- If ALL pass → proceed to Phase 3.
- If ANY still fail → deploy swarm again (Step 2b). Maximum 3 swarm rounds.
- If still failing after 3 rounds → stop, report all remaining errors to the user. Do NOT proceed.

**Important:** Each swarm round re-runs ALL checks, not just the ones that failed. A type error fix can introduce a lint error. A lint fix can break a test. The full suite must pass together.

### Phase 3 -- Commit

1. Run `git diff --name-only` to see changed files.
2. Stage specific files with `git add <file1> <file2> ...` -- NEVER use `git add .` or `git add -A`.
3. Write a bisected commit message that includes the Linear issue ID:
   - Format: `<type>(<scope>): <description> [WAK-XX]`
   - If multiple logical changes exist, make multiple commits.
4. Commit with the message.

### Phase 4 -- Push and PR

1. `git push -u origin <branch-name>`
2. `/opt/homebrew/bin/gh pr create --fill` to create the PR.
3. Verify PR was created successfully.

### Phase 5 -- Merge

1. `/opt/homebrew/bin/gh pr merge --squash --delete-branch`
2. If merge fails (CI checks, review required), report the blocker.
3. `git checkout main && git pull`
4. Verify the commit is on main with `git log --oneline -1`.

### Phase 6 -- Log Quality Metrics

**6a. Linear comment** (if issue ID found in Phase 1):
Post a structured comment to the issue via Linear MCP:

```
## Ship Report — [PASS/FAIL]
**Engineer:** <engineer_name> (<engineer_email>)
**Date:** YYYY-MM-DD
**Branch:** <branch-name>
**Tier 1 Results:**
- tsc: PASS/FAIL (X errors)
- eslint: PASS/FAIL (X warnings, Y errors)
- tests: PASS/FAIL (X passed, Y failed)
- secrets: PASS/FAIL (X found)
- PHI: PASS/FAIL (X found)
**Attempts:** X (how many times /ship was run before passing)
**Files changed:** X
**Lines changed:** +X / -Y
```

**6b. PostHog event** (fire and forget — don't block on this):
```bash
irun bash -c 'curl -s -X POST "https://us.i.posthog.com/capture/" \
  -H "Content-Type: application/json" \
  -d "{
    \"api_key\": \"$POSTHOG_PROJECT_API_KEY\",
    \"event\": \"ship_attempt\",
    \"distinct_id\": \"$(git config user.name || echo unknown)\",
    \"properties\": {
      \"issue_id\": \"<ISSUE_ID>\",
      \"branch\": \"$(git branch --show-current)\",
      \"tsc_pass\": <true/false>,
      \"tsc_errors\": <N>,
      \"eslint_pass\": <true/false>,
      \"eslint_errors\": <N>,
      \"tests_pass\": <true/false>,
      \"tests_failed\": <N>,
      \"secrets_found\": <N>,
      \"phi_found\": <N>,
      \"overall_pass\": <true/false>,
      \"attempt_number\": <N>,
      \"files_changed\": <N>,
      \"lines_added\": <N>,
      \"lines_removed\": <N>
    }
  }"'
```
Replace `<ISSUE_ID>`, `<N>`, `<true/false>` with actual values from Phase 2 results.
Infisical keys: `POSTHOG_PROJECT_API_KEY` (for capture). `POSTHOG_PERSONAL_API_KEY` (for querying in /quality-dashboard).

### Phase 7 -- Update Linear to Done

If a Linear issue ID was found:
1. Set issue status to **"Done"** via Linear MCP or API
2. Post final comment: "Shipped to main at [commit-sha]. PR #[number] merged by [engineer_name]."

**This is mandatory. An issue is NOT done until Linear says Done.**

If `/ship` fails at any phase:
- Set issue status back to **"In Progress"** (not "In Review")
- Post comment: "Ship failed at [phase]: [error summary]. Returning to In Progress."

### Phase 8 -- Report

Report: "Shipped <issue-id>: <commit-message>. Now on main at <short-sha>. Linear updated to Done."
