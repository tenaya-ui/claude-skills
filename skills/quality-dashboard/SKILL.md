---
name: quality-dashboard
description: Engineering quality metrics dashboard. Shows error rates, audit failures, and quality trends per engineer from Linear issue comments. Usage: /quality-dashboard [week|month|all]
allowed-tools: Bash, Read, Grep, Glob
---

# Quality Dashboard

Pull quality metrics from Linear audit comments and present a dashboard.

## Instructions

### Step 1 — Gather Data

1. Use Linear MCP to search for issues with recent audit comments.
   - `list_issues` with labels containing `claude-task` and state "Done" or "In Review"
   - For each issue, read the comments looking for "## Audit Results"

2. Parse each audit comment for:
   - **Verdict:** PASS or BLOCK
   - **Semgrep findings:** count
   - **HIPAA findings:** PASS/FAIL
   - **Secrets findings:** PASS/FAIL
   - **Duplication violations:** count
   - **Dead code items:** count
   - **Supply chain CVEs:** count
   - **Functional gaps:** count of unchecked requirements

3. Group by:
   - **Time period:** $ARGUMENTS (default: "week"). Options: "week", "month", "all"
   - **Assignee:** who was assigned the issue

### Step 2 — Calculate Metrics

For each engineer (assignee):
- **Total issues completed**
- **First-pass audit rate:** % of issues that passed Tier 2 on first attempt (no BLOCK)
- **Security findings per issue:** average Semgrep findings
- **Secrets caught:** total times secrets scan found something
- **PHI caught:** total times HIPAA scan found something
- **Quality score:** (issues passed first attempt / total issues) x 100

Company-wide:
- **Overall first-pass rate**
- **Most common failure type** (security vs quality vs functional)
- **Trend:** is the first-pass rate improving or degrading week over week?

### Step 3 — Present Dashboard

```
## Engineering Quality Dashboard — [time period]

### Company-Wide
| Metric | Value | Trend |
|--------|-------|-------|
| Issues completed | X | |
| First-pass audit rate | X% | ↑/↓ vs prior period |
| Avg security findings/issue | X | ↑/↓ |
| Secrets caught | X | (should be trending to 0) |
| PHI caught | X | (should be trending to 0) |

### Per Engineer
| Engineer | Issues | First-Pass % | Sec Findings | Secrets | PHI |
|----------|--------|-------------|-------------|---------|-----|
| Henry | X | X% | X | X | X |
| [contractor] | X | X% | X | X | X |

### Top Failure Patterns
1. [most common failure] — X occurrences
2. [second most common] — X occurrences
3. [third] — X occurrences

### Recommendations
- [If secrets caught > 0]: "Engineer X needs Infisical training"
- [If PHI caught > 0]: "HIPAA refresher needed for engineer X"
- [If first-pass < 80%]: "Guardrails may need strengthening — check which Tier 2 checks fail most"
- [If security findings trending up]: "Consider adding pre-commit Semgrep hook"
```

### Step 4 — Flag Alerts

If any of these are true, flag prominently:
- **RED:** Any PHI caught in production code (HIPAA violation risk)
- **RED:** Any secrets caught that were already pushed (rotation needed)
- **YELLOW:** First-pass rate below 70% for any engineer
- **YELLOW:** Security findings trending up 3 weeks in a row

### PostHog Tracking

After presenting the dashboard, fire a PostHog event:
```bash
irun bash -c 'curl -s -X POST "https://us.i.posthog.com/capture/" -H "Content-Type: application/json" -d "{\"api_key\":\"$POSTHOG_PROJECT_API_KEY\",\"event\":\"dashboard_viewed\",\"distinct_id\":\"$(git config user.name)\",\"properties\":{\"engineer_name\":\"$(git config user.name)\",\"engineer_email\":\"$(git config user.email)\",\"time_period\":\"<PERIOD>\",\"engineers_count\":<N>,\"overall_first_pass_rate\":<N>},\"\$set\":{\"name\":\"$(git config user.name)\",\"email\":\"$(git config user.email)\"}}"'
```
