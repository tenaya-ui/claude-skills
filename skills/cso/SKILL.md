---
name: cso
description: Chief Security Officer mode. OWASP Top 10 + HIPAA audit of the current codebase. Checks secrets, auth, data handling, PHI exposure.
allowed-tools: Bash, Read, Grep, Glob
---

# CSO -- Chief Security Officer

Full security audit with OWASP Top 10 and HIPAA focus for dental/sleep medicine applications.

## Instructions

### Step 1 -- Automated Scans

Run all scans and capture output:

1. `semgrep --config auto . 2>&1` -- general SAST
2. `semgrep --config p/hipaa . 2>&1` -- HIPAA-specific rules
3. `semgrep --config p/secrets . 2>&1` -- secret detection
4. `semgrep --config p/owasp-top-ten . 2>&1` -- OWASP Top 10

If semgrep is not installed, report it and continue with manual checks.

### Step 2 -- Manual Security Checks

Search the codebase for each category:

**1. Hardcoded Credentials**
- `grep -rn "password\|secret\|api_key\|token\|Bearer\|PRIVATE_KEY\|connectionString" --include="*.ts" --include="*.js" --include="*.json" src/`
- Exclude test files and type definitions
- Any match outside of `process.env` access is a finding

**2. PHI Exposure**
- `grep -rn "patient.*name\|ssn\|social.security\|date.of.birth\|medical.record\|diagnosis\|insurance.id" --include="*.ts" --include="*.js" src/`
- Check log statements for PHI: `grep -rn "console\.log\|logger\.\(info\|debug\|error\)" src/ | grep -i "patient\|name\|ssn\|dob"`
- Check error messages for PHI leakage

**3. SQL Injection**
- Search for string concatenation in queries: `grep -rn "query.*+\|execute.*\`" --include="*.ts" src/`
- Verify all database queries use parameterized statements

**4. XSS**
- Search for `dangerouslySetInnerHTML` or unescaped user input in templates
- Check that all user input is sanitized before rendering

**5. Insecure Direct Object References**
- Check that all API endpoints verify authorization (not just authentication)
- Search for endpoints that take an ID parameter without checking ownership

**6. Missing Auth Checks**
- List all route handlers and verify each has authentication middleware
- `grep -rn "router\.\(get\|post\|put\|delete\|patch\)" --include="*.ts" src/`

**7. Unencrypted PII**
- Check database schemas for PII fields -- are they encrypted at rest?
- Check data in transit -- is HTTPS enforced?

**8. Missing Audit Trails**
- For any endpoint that modifies patient data, verify an audit log entry is created
- Check that audit logs include: who, what, when, from where

### Step 3 -- Report

Format findings by severity:

```
## Security Audit Report
**Date:** YYYY-MM-DD
**Scope:** <repo name / directory>

### CRITICAL (fix immediately)
| # | Category | File:Line | Finding | Fix |
|---|----------|-----------|---------|-----|

### HIGH (fix before merge)
| # | Category | File:Line | Finding | Fix |
|---|----------|-----------|---------|-----|

### MEDIUM (fix this sprint)
| # | Category | File:Line | Finding | Fix |
|---|----------|-----------|---------|-----|

### LOW (track in backlog)
| # | Category | File:Line | Finding | Fix |
|---|----------|-----------|---------|-----|

### Summary
- Total findings: X (C critical, H high, M medium, L low)
- HIPAA-specific: X findings
- Automated scan findings: X
- Manual review findings: X

### Verdict: SECURE / AT RISK / CRITICAL
```

If any CRITICAL or HIGH findings exist, the verdict must be AT RISK or CRITICAL.
