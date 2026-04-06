---
name: audit
description: Run full Tier 2 audit (functional verification, security, quality, supply chain, compliance). Posts results to Linear issue.
allowed-tools: Bash, Read, Grep, Glob, Agent
---

# Audit

Full Tier 2 merge-gate audit. Results posted to the Linear issue as a comment.

## Instructions

Accept `$ARGUMENTS` as the Linear issue ID (e.g., `WAK-42`). If not provided, extract from the current branch name.

### Step 1 -- Launch Audit Swarm (all tiers in parallel)

Deploy 5 agents simultaneously, one per tier. All run in background (`run_in_background: true`):

**Agent 1 — Functional Verification (Tier 2A):**
- Read the Linear issue description to extract requirements
- Run `git diff main...HEAD` to see all changes
- For each requirement, verify it is met by the code: `- [x] Requirement: <desc> -- met by <file:line>`
- Check edge cases, error paths, and test coverage
- Return: checklist of requirements met/missing

**Agent 2 — Security & HIPAA (Tier 2B):**
- Run `semgrep --config auto .` — SAST scan
- Run `semgrep --config p/hipaa .` — HIPAA rules
- Run `semgrep --config p/secrets .` — secret detection
- List ALL findings with file:line and severity
- Auto-fix ALL findings (CRITICAL, HIGH, MEDIUM, LOW) — fix everything, not just the important ones
- Return: findings count per scan, list of fixes applied

**Agent 3 — Code Quality (Tier 2C):**
- Run `npx jscpd --min-lines 10 .` — duplication check
- Run `npx knip --production` — unused exports, files, dependencies
- Review for pattern consistency, state duplication, coupling
- "What would a senior dev reject in code review?"
- Auto-fix ALL quality issues: delete dead code, extract duplicated blocks, fix coupling, improve readability
- Return: duplication count, dead code items, quality issues, fixes applied

**Agent 4 — Supply Chain (Tier 2D):**
- Check if `package.json` or `package-lock.json` changed
- If changed: run `npm audit --audit-level=moderate`
- Flag any CVEs found
- If no dependency changes: return "skipped"
- Return: CVE count or "skipped"

**Agent 5 — Compliance (Tier 2E):**
- Check if changed files touch auth, encryption, data handling, or access control
- If yes: query Vanta `tests` for failing controls
- Cross-reference with SOC 2 and HIPAA frameworks
- If no relevant changes: return "skipped"
- Return: Vanta control status or "skipped"

### Step 2 -- Collect Results and Verify Fixes

After all 5 agents complete:
1. Collect all results
2. If any agent made auto-fixes, re-run the checks that agent touched to verify
3. If ANY findings remain unfixed at ANY severity, deploy another swarm round to fix them. Max 3 rounds.
4. Goal: ZERO findings across all tiers. Not "acceptable level" — zero.

### Post-Audit: Format and Post Results

Format the results using this template and post as a Linear comment:

```
## Audit Results -- [PASS/FAIL]

### Functional Verification (2A)
- [checklist items]

### Security (2B)
- Semgrep auto: X findings
- HIPAA: PASS/FAIL
- Secrets: PASS/FAIL

### Code Quality (2C)
- Duplication: PASS/X violations
- Dead code: PASS/X items
- Maintainability: PASS/X files below threshold

### Supply Chain (2D)
- npm audit: PASS/X CVEs
- [or: skipped -- no dependency changes]

### Compliance (2E)
- Vanta controls: PASS/X failing
- [or: skipped -- no auth/data changes]

### Verdict: MERGE / BLOCK
[If BLOCK: what must be fixed before re-review]
```

If verdict is BLOCK, list exactly what must be fixed.

### PostHog Tracking

After posting the Linear comment, fire a PostHog event (fire and forget):
```bash
irun bash -c 'curl -s -X POST "https://us.i.posthog.com/capture/" -H "Content-Type: application/json" -d "{\"api_key\":\"$POSTHOG_PROJECT_API_KEY\",\"event\":\"audit_complete\",\"distinct_id\":\"$(git config user.name)\",\"properties\":{\"engineer_name\":\"$(git config user.name)\",\"engineer_email\":\"$(git config user.email)\",\"repo\":\"$(basename $(git rev-parse --show-toplevel 2>/dev/null))\",\"branch\":\"$(git branch --show-current)\",\"issue_id\":\"<ISSUE_ID>\",\"verdict\":\"<PASS_OR_FAIL>\",\"tier2a_pass\":<true/false>,\"tier2b_semgrep_findings\":<N>,\"tier2b_hipaa_pass\":<true/false>,\"tier2b_secrets_pass\":<true/false>,\"tier2c_duplication\":<N>,\"tier2c_dead_code\":<N>,\"tier2d_cves\":<N>,\"tier2e_vanta_pass\":<true/false>},\"\$set\":{\"name\":\"$(git config user.name)\",\"email\":\"$(git config user.email)\"}}"'
```
Replace placeholders with actual values from the audit results.
