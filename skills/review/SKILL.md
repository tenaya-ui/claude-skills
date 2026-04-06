---
name: review
description: Cross-model code review. Runs OpenAI Codex CLI to review the current branch diff, then synthesizes findings. Catches blind spots from same-model review.
allowed-tools: Bash, Read, Grep, Glob
---

# Review

Cross-model code review that catches blind spots a single-model review would miss.

## Instructions

### Step 1 -- Get the Diff

1. Run `git diff main...HEAD` to get all changes on this branch.
2. If no diff, report "No changes to review" and stop.
3. Run `git diff main...HEAD --stat` for a summary of changed files.

### Step 2 -- Cross-Model Review (Codex CLI)

1. Check if Codex CLI is available: `which codex`
2. If available, run Codex to review the diff:
   - `git diff main...HEAD | codex --approval-mode full-auto "Review this diff for bugs, security issues, and code quality problems. List each finding with file:line, severity (CRITICAL/HIGH/MEDIUM/LOW), and a one-line fix."`
3. If Codex is not available, skip this step and note "Codex CLI not found -- skipping cross-model review. Install with: npm i -g @openai/codex"

### Step 3 -- Internal Review Checklist

Review the diff against these categories. For each, list findings with file:line:

1. **SQL Safety:** Parameterized queries? No string concatenation in queries? No raw user input in SQL?
2. **LLM Trust Boundaries:** Is LLM output treated as untrusted? No direct execution of LLM-generated code? Prompt injection defenses?
3. **Secret Exposure:** No hardcoded keys, tokens, connection strings? No secrets in error messages or logs?
4. **Error Handling:** All async operations have try/catch? Errors are logged with context? No swallowed errors? User-facing errors are safe (no stack traces)?
5. **Test Coverage:** Every new function has a test? Edge cases tested? Error paths tested? No test-only code in production files?
6. **Type Safety:** No `any` types? Strict null checks? Zod validation at boundaries?
7. **Business Logic:** Does the code match the requirements? Are business rules correctly implemented? Edge cases for the domain (dental/sleep medicine specifics)?

### Step 4 -- Classify Findings

For each finding from both reviews:

- **AUTO-FIX:** Safe to apply automatically (typos, missing types, unused imports, simple null checks). Apply these fixes immediately.
- **ASK:** Needs human decision (architectural changes, business logic questions, trade-off decisions). Present these to the user.

### Step 5 -- Report

```
## Code Review -- <branch-name>

### Cross-Model (Codex)
[findings or "skipped"]

### Internal Review
| Category | Status | Findings |
|----------|--------|----------|

### Auto-Fixed
- [list of fixes applied]

### Needs Decision
- [list of findings requiring human input]
```

### PostHog Tracking

After the report, fire a PostHog event:
```bash
irun bash -c 'curl -s -X POST "https://us.i.posthog.com/capture/" -H "Content-Type: application/json" -d "{\"api_key\":\"$POSTHOG_PROJECT_API_KEY\",\"event\":\"review_complete\",\"distinct_id\":\"$(git config user.name)\",\"properties\":{\"engineer_name\":\"$(git config user.name)\",\"engineer_email\":\"$(git config user.email)\",\"repo\":\"$(basename $(git rev-parse --show-toplevel 2>/dev/null))\",\"branch\":\"$(git branch --show-current)\",\"codex_available\":<true/false>,\"auto_fixes_applied\":<N>,\"findings_for_human\":<N>,\"severity_critical\":<N>,\"severity_high\":<N>,\"severity_medium\":<N>,\"severity_low\":<N>},\"\$set\":{\"name\":\"$(git config user.name)\",\"email\":\"$(git config user.email)\"}}"'
```
