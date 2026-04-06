# Spec Template Reference

When creating a feature spec, use this structure. Save to `specs/[feature-name]/spec.md` in the project repo.

## Template

# Feature: [Name]

## Problem
[Who has this problem? Why does it matter? What happens if we don't solve it?]

## Solution
[One paragraph describing what we're building. Not how — what.]

## Acceptance Criteria
- [ ] Given [context], when [action], then [expected result]
- [ ] Given [context], when [action], then [expected result]
- [ ] Error: when [failure case], then [error behavior + user message]

## Data Model
[TypeScript interfaces — field names, types, constraints, required vs optional]

## API Contract
[For each endpoint: method, path, request shape, response shape, status codes, auth requirements]

## Constraints
- Performance: [specific targets, e.g., "< 200ms p95 response time"]
- Security: [auth requirements, data handling, encryption needs]
- HIPAA: [does this touch PHI? If yes, what safeguards?]
- Dependencies: [what external systems does this integrate with?]

## Out of Scope
- [Explicit list of what we are NOT building in this iteration]

## Tasks
1. [ ] [Atomic task — can be completed and verified independently]
2. [ ] [Atomic task]
3. [P] [Parallelizable task — can run alongside others]

## Spec Review Checklist
- [ ] All acceptance criteria are testable (Given/When/Then)
- [ ] No ambiguous requirements (no "should", "might", "could")
- [ ] Error paths documented
- [ ] Out-of-scope items explicit
- [ ] HIPAA implications assessed
- [ ] Data models include types and constraints
- [ ] An AI agent could implement each criterion without asking questions