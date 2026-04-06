# Two-Tier Closed-Loop Audit System

## Tier 1 — Every Commit (<60 seconds, CANNOT BE SKIPPED)
1. `npx tsc --noEmit` — type errors
2. `npx eslint . --quiet` — code quality (eslint-plugin-sonarjs + security rules)
3. `npm test` — all tests must pass
4. Secrets regex scan — no hardcoded keys, tokens, connection strings
5. PHI regex scan — no patient data in code, comments, or logs
- **ANY failure → fix before pushing.** No exceptions.
- PostToolUse hook runs tsc on every Write/Edit automatically.
- **Required devDeps:** eslint, @typescript-eslint/parser, @typescript-eslint/eslint-plugin, eslint-plugin-sonarjs, eslint-plugin-security

## Tier 2 — At Merge Gate (use `/audit` skill for full details)
- **2A Functional:** Read Linear issue → read diff → verify each requirement met by [file:line]. Missing requirement → back to In Progress.
- **2B Security:** `semgrep --config auto .`, `semgrep --config p/hipaa .`, `semgrep --config p/secrets .`. Secrets/PHI found → fix immediately.
- **2C Quality:** `npx jscpd --min-lines 10`, `npx knip --production`, `npx fta --json`. "What would a senior dev reject?"
- **2D Supply Chain:** `npm audit --audit-level=moderate` (only if deps changed).
- **2E Compliance:** Check Vanta controls (only if auth/data changed).

## Closed Loop
- Any failure → back to In Progress → fix → rerun. CRITICAL/HIGH unfixed → escalate to Henry, do NOT merge.
- Post results to Linear as comment (format in `/audit` skill).
