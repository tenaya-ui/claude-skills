# PostHog Event Schema — Enterprise Engineering Analytics

## Setup
- `POSTHOG_PROJECT_API_KEY` — in Infisical. For capturing events (write). Starts with `phc_`.
- `POSTHOG_PERSONAL_API_KEY` — in Infisical. For querying events (read). Starts with `phx_`.
- Host: `https://us.i.posthog.com`
- Access via `irun` which injects from Infisical.

## Person Properties (set once per engineer via $set)

Every engineer gets a profile in PostHog. Set on first event:

```json
{
  "$set": {
    "name": "Jane Contractor",
    "email": "jane@contractor.com",
    "role": "contractor",
    "team": "Wakewellnow",
    "start_date": "2026-04-10",
    "github_username": "janedev"
  }
}
```

Roles: `ceo`, `engineer`, `contractor`, `non-technical`
This lets you filter dashboards by role — e.g., "how are contractors performing vs employees?"

## Standard Properties (on EVERY event)

Every event MUST include these properties:

```json
{
  "engineer_name": "$(git config user.name)",
  "engineer_email": "$(git config user.email)",
  "repo": "$(basename $(git rev-parse --show-toplevel 2>/dev/null) || echo unknown)",
  "branch": "$(git branch --show-current 2>/dev/null || echo unknown)",
  "issue_id": "<from branch name or /start-task>",
  "project": "<Linear project name if known>",
  "timestamp_local": "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
}
```

---

## LIFECYCLE EVENTS (12 total)

### 1. `task_started`
Fired by `/start-task`. Marks the beginning of work on an issue.

```json
{
  "event": "task_started",
  "properties": {
    "issue_id": "WAK-42",
    "issue_title": "Build patient intake form",
    "issue_priority": "high",
    "issue_labels": ["claude-task", "feature"],
    "issue_estimate": null,
    "had_spec": true,
    "spec_path": "specs/patient-intake/spec.md"
  }
}
```
**Why:** Measures time-to-ship (task_started → ship_passed). Tracks whether specs exist before work starts.

### 2. `spec_created`
Fired by `/spec`.

```json
{
  "event": "spec_created",
  "properties": {
    "feature_name": "patient-intake",
    "spec_path": "specs/patient-intake/spec.md",
    "acceptance_criteria_count": 8,
    "has_data_model": true,
    "has_api_contract": true,
    "has_hipaa_section": true,
    "linked_issue_id": "WAK-42"
  }
}
```
**Why:** Tracks spec discipline. Teams that skip specs have higher rework rates.

### 3. `plan_created`
Fired by `/plan`.

```json
{
  "event": "plan_created",
  "properties": {
    "project_name": "Patient Intake System",
    "milestones_created": 3,
    "issues_created": 12,
    "labels_distribution": {"claude-task": 8, "human-task": 3, "henry-review": 1},
    "source": "spec"
  }
}
```
**Why:** Tracks planning discipline and task decomposition quality.

### 4. `ship_attempt`
Fired EVERY time `/ship` runs — pass or fail.

```json
{
  "event": "ship_attempt",
  "properties": {
    "attempt_number": 1,
    "overall_pass": false,
    "failed_phase": "tier1_eslint",

    "tsc_pass": true,
    "tsc_errors": 0,
    "tsc_warnings": 2,

    "eslint_pass": false,
    "eslint_errors": 3,
    "eslint_warnings": 7,
    "eslint_fixable": 2,

    "tests_pass": true,
    "tests_total": 42,
    "tests_passed": 42,
    "tests_failed": 0,
    "tests_skipped": 0,
    "test_duration_ms": 3200,

    "secrets_pass": true,
    "secrets_found": 0,
    "secrets_types": [],

    "phi_pass": true,
    "phi_found": 0,
    "phi_locations": [],

    "files_changed": 5,
    "lines_added": 120,
    "lines_removed": 30,
    "net_lines": 90,
    "files_over_300_lines": 0,
    "new_files_created": 2,
    "test_files_changed": 2,
    "test_to_source_ratio": 0.67
  }
}
```
**Why:** The core quality metric. Attempt_number > 1 means they failed and retried. Failed_phase tells you WHICH check catches the most issues (so you know where to add more guardrails or training).

### 5. `ship_passed`
Fired only when `/ship` succeeds (merged to main). Separate from ship_attempt so you can easily count successes.

```json
{
  "event": "ship_passed",
  "properties": {
    "total_attempts": 2,
    "minutes_from_task_start": 45,
    "pr_number": 127,
    "pr_url": "https://github.com/org/repo/pull/127",
    "commit_sha": "abc123",
    "commit_message": "feat(intake): add patient intake form [WAK-42]",
    "merge_method": "squash"
  }
}
```
**Why:** `minutes_from_task_start` is your cycle time. `total_attempts` is your first-pass rate denominator.

### 6. `audit_complete`
Fired by `/audit`.

```json
{
  "event": "audit_complete",
  "properties": {
    "verdict": "PASS",

    "tier2a_functional_pass": true,
    "tier2a_requirements_total": 5,
    "tier2a_requirements_met": 5,
    "tier2a_requirements_missing": 0,
    "tier2a_edge_cases_covered": true,
    "tier2a_error_paths_covered": true,
    "tier2a_has_tests": true,

    "tier2b_security_pass": true,
    "tier2b_semgrep_findings": 2,
    "tier2b_semgrep_critical": 0,
    "tier2b_semgrep_high": 0,
    "tier2b_semgrep_medium": 1,
    "tier2b_semgrep_low": 1,
    "tier2b_hipaa_pass": true,
    "tier2b_hipaa_findings": 0,
    "tier2b_secrets_pass": true,
    "tier2b_secrets_found": 0,

    "tier2c_quality_pass": true,
    "tier2c_duplication_violations": 0,
    "tier2c_dead_code_items": 1,
    "tier2c_maintainability_score": 85,
    "tier2c_files_below_threshold": 0,

    "tier2d_ran": false,
    "tier2d_reason": "no dependency changes",
    "tier2d_cves": 0,

    "tier2e_ran": false,
    "tier2e_reason": "no auth/data changes",
    "tier2e_vanta_controls_failing": 0
  }
}
```
**Why:** Granular per-tier tracking lets you see which quality dimension is weakest across your team.

### 7. `review_complete`
Fired by `/review`.

```json
{
  "event": "review_complete",
  "properties": {
    "codex_available": true,
    "codex_findings": 4,

    "internal_findings": 3,
    "total_findings": 7,

    "auto_fixes_applied": 5,
    "findings_for_human": 2,

    "severity_critical": 0,
    "severity_high": 1,
    "severity_medium": 3,
    "severity_low": 3,

    "categories": {
      "sql_safety": 0,
      "llm_trust": 0,
      "secret_exposure": 0,
      "error_handling": 1,
      "test_coverage": 2,
      "type_safety": 1,
      "business_logic": 3
    }
  }
}
```
**Why:** Category breakdown shows which code quality dimensions each engineer struggles with.

### 8. `investigation_started`
Fired by `/investigate`.

```json
{
  "event": "investigation_started",
  "properties": {
    "trigger": "test_failure",
    "error_message": "TypeError: Cannot read property 'id' of undefined",
    "file": "src/routes/claims.ts",
    "line": 42
  }
}
```
**Why:** High investigation count = either bad code quality or engineer working on hard problems. Context matters.

### 9. `security_scan`
Fired by `/cso`.

```json
{
  "event": "security_scan",
  "properties": {
    "scan_type": "comprehensive",
    "owasp_findings": 3,
    "hipaa_findings": 0,
    "secrets_archaeology_findings": 0,
    "supply_chain_findings": 1,
    "total_critical": 0,
    "total_high": 1,
    "total_medium": 2,
    "total_low": 1
  }
}
```
**Why:** Tracks security posture over time. Trending up = problem.

### 10. `onboard_completed`
Fired by `/onboard`.

```json
{
  "event": "onboard_completed",
  "properties": {
    "git_identity_was_set": false,
    "github_auth_was_set": true,
    "project": "wakewell-scheduler",
    "time_to_first_task_minutes": null
  }
}
```
**Why:** Tracks onboarding friction. `git_identity_was_set: false` means Step 0 caught a missing identity.

### 11. `friction_log_completed`
Fired by `/friction-log`.

```json
{
  "event": "friction_log_completed",
  "properties": {
    "target_url": "https://wakewell.com",
    "friction_points_major": 3,
    "friction_points_medium": 5,
    "friction_points_minor": 8,
    "total_friction_points": 16,
    "linear_issues_created": 5,
    "output_path": "docs/friction-logs/2026-04-05-wakewell.md"
  }
}
```
**Why:** Tracks taste discipline. Are friction logs happening? Are they producing action items?

### 12. `retro_completed`
Fired by `/retro`.

```json
{
  "event": "retro_completed",
  "properties": {
    "lessons_captured": 3,
    "rules_added_to_claude_md": 1,
    "issues_created": 2,
    "session_duration_minutes": 120
  }
}
```
**Why:** Tracks learning loops. Teams that retro improve; teams that don't repeat mistakes.

---

## HOW TO SEND EVENTS

Standard curl template for any skill:

```bash
irun bash -c 'curl -s -X POST "https://us.i.posthog.com/capture/" \
  -H "Content-Type: application/json" \
  -d "{
    \"api_key\": \"$POSTHOG_PROJECT_API_KEY\",
    \"event\": \"EVENT_NAME\",
    \"distinct_id\": \"$(git config user.name || echo unknown)\",
    \"properties\": {
      \"engineer_name\": \"$(git config user.name || echo unknown)\",
      \"engineer_email\": \"$(git config user.email || echo unknown)\",
      \"repo\": \"$(basename $(git rev-parse --show-toplevel 2>/dev/null) || echo unknown)\",
      \"branch\": \"$(git branch --show-current 2>/dev/null || echo unknown)\",
      EVENT_SPECIFIC_PROPERTIES
    },
    \"\$set\": {
      \"name\": \"$(git config user.name || echo unknown)\",
      \"email\": \"$(git config user.email || echo unknown)\"
    }
  }"'
```

The `$set` block updates the person profile on every event — so person properties stay current automatically.

---

## POSTHOG DASHBOARDS TO BUILD

### Dashboard 1: CEO Overview (check weekly)
| Insight | Type | Shows |
|---------|------|-------|
| Issues shipped this week | Trend | `ship_passed` count over time |
| First-pass rate | Formula | `ship_passed where total_attempts=1` / `ship_passed` total |
| Avg cycle time | Trend | `ship_passed` → avg `minutes_from_task_start` |
| Active engineers | Unique users | `task_started` distinct count this week |
| Quality score by engineer | Table | `ship_attempt` → `overall_pass` rate grouped by `engineer_name` |

### Dashboard 2: Quality Deep Dive
| Insight | Type | Shows |
|---------|------|-------|
| Most common failure phase | Breakdown | `ship_attempt where overall_pass=false` → breakdown by `failed_phase` |
| Security findings trend | Trend | `audit_complete` → avg `tier2b_semgrep_findings` over time |
| Test coverage trend | Trend | `ship_attempt` → avg `test_to_source_ratio` over time |
| Code churn | Trend | `ship_attempt` → avg `net_lines` over time (growing = complexity) |
| Files over 300 lines | Trend | `ship_attempt` → sum `files_over_300_lines` (should trend to 0) |

### Dashboard 3: Risk Alerts (check daily)
| Insight | Type | Alert Threshold |
|---------|------|----------------|
| Secrets caught | Trend | `ship_attempt where secrets_found > 0` → alert if ANY |
| PHI caught | Trend | `ship_attempt where phi_found > 0` → alert if ANY (HIPAA risk) |
| Critical security findings | Trend | `audit_complete where tier2b_semgrep_critical > 0` → alert if ANY |
| Engineer first-pass below 60% | Table | Group by engineer, filter `< 60%` → needs training |
| High investigation rate | Trend | `investigation_started` count per engineer → outliers need help |

### Dashboard 4: Process Compliance
| Insight | Type | Shows |
|---------|------|-------|
| Spec before code rate | Formula | `task_started where had_spec=true` / `task_started` total |
| Review before ship rate | Funnel | `ship_attempt` → was there a `review_complete` for same `issue_id` before? |
| Retro frequency | Trend | `retro_completed` count per week (target: at least 1) |
| Friction log frequency | Trend | `friction_log_completed` count per month (target: at least 1) |
| Planning before building | Funnel | `spec_created` → `plan_created` → `task_started` → `ship_passed` |

### Dashboard 5: Per-Engineer Profile
| Insight | Type | Shows |
|---------|------|-------|
| Issues completed (all time) | Number | `ship_passed` count for this person |
| First-pass rate | Number | Their personal pass rate |
| Most common failure | Breakdown | What `failed_phase` they hit most |
| Avg cycle time | Number | Avg `minutes_from_task_start` |
| Security findings per issue | Number | Avg `tier2b_semgrep_findings` per `audit_complete` |
| Improvement trend | Trend | First-pass rate over last 12 weeks (should go up) |
| Spec discipline | Percentage | % of their `task_started` where `had_spec=true` |

---

## POSTHOG ALERTS (Webhook or Email)

Set these up in PostHog → Data Management → Actions:

| Alert | Condition | Action |
|-------|-----------|--------|
| **RED: PHI in code** | `ship_attempt` where `phi_found > 0` | Email Henry immediately |
| **RED: Secrets in code** | `ship_attempt` where `secrets_found > 0` | Email Henry immediately |
| **RED: Critical security** | `audit_complete` where `tier2b_semgrep_critical > 0` | Email Henry immediately |
| **YELLOW: Low first-pass** | Engineer's weekly first-pass rate < 60% | Weekly digest to Henry |
| **YELLOW: No specs** | `task_started` where `had_spec=false` 3+ times in a week | Weekly digest |
| **GREEN: Improving** | Engineer's first-pass rate up 10%+ week-over-week | Positive reinforcement |

---

## COHORTS (Group Engineers)

Create these in PostHog for filtering:

| Cohort | Definition | Use |
|--------|-----------|-----|
| `ceo` | `role = ceo` | Filter Henry out of "employee" metrics |
| `engineers` | `role = engineer` | Full-time team metrics |
| `contractors` | `role = contractor` | Contractor performance |
| `non-technical` | `role = non-technical` | Track non-coder success rate |
| `new-hires` | `start_date` within last 30 days | Onboarding effectiveness |
| `struggling` | First-pass rate < 60% last 2 weeks | Who needs help |
