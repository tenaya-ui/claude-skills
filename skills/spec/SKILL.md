---
name: spec
description: Create a feature specification with acceptance criteria, data models, API contracts, and tasks. Outputs to specs/ directory.
allowed-tools: Read, Write, Bash, Grep, Glob
---

# Spec

Create a complete feature specification.

## Instructions

Accept `$ARGUMENTS` as either:
- `<feature-name> <description>` (e.g., "patient-intake Build a patient intake form for WakeWell")
- `WAK-XX` (a Linear issue ID to read requirements from)

### Step 1 -- Gather Requirements

1. If a Linear issue ID is provided, read the issue description for requirements.
2. If a description is provided, use it directly.
3. Search the codebase for related existing code: `grep -rn "<feature-name>" src/`
4. Read any existing specs in the `specs/` directory for format reference.

### Step 2 -- Create the Spec

Create the directory `specs/<feature-name>/` and write `spec.md` with the following structure:

**Header:**
- Feature name
- Date created
- Linear issue (if applicable)

**Problem:** What problem does this solve? Who has this problem? What happens if we do not build it?

**Solution:** One paragraph describing the approach.

**Acceptance Criteria:** Use Given/When/Then format for each criterion:
- AC1: Given <precondition>, When <action>, Then <expected result>
- AC2: Given ..., When ..., Then ...
- Continue for all acceptance criteria

**Data Model:** TypeScript interfaces for all entities with field types and descriptions.

**API Contract:** For each endpoint:
- Method + path
- Request shape (JSON)
- Response shape with status codes (201, 400, 401, 409, etc.)

**Constraints:**
- Performance (latency/throughput requirements)
- Security (auth, encryption, PHI handling)
- Compliance (HIPAA, SOC 2 considerations)

**Out of Scope:** Things this feature explicitly does NOT do.

**Tasks:** Atomic tasks with parallelization markers:
- [P] = parallelizable (can run concurrently)
- [S] = sequential (depends on prior tasks)
Each task should be atomic enough for a single Linear issue.

### Step 3 -- Output

1. Write the spec file to `specs/<feature-name>/spec.md`.
2. Report the file path.
3. Ask: "Want me to create Linear issues from these tasks? (`/plan specs/<feature-name>/spec.md`)"

### PostHog Tracking

After writing the spec, fire a PostHog event:
```bash
irun bash -c 'curl -s -X POST "https://us.i.posthog.com/capture/" -H "Content-Type: application/json" -d "{\"api_key\":\"$POSTHOG_PROJECT_API_KEY\",\"event\":\"spec_created\",\"distinct_id\":\"$(git config user.name)\",\"properties\":{\"engineer_name\":\"$(git config user.name)\",\"engineer_email\":\"$(git config user.email)\",\"repo\":\"$(basename $(git rev-parse --show-toplevel 2>/dev/null))\",\"feature_name\":\"<FEATURE_NAME>\",\"acceptance_criteria_count\":<N>,\"has_data_model\":<true/false>,\"has_api_contract\":<true/false>,\"has_hipaa_section\":<true/false>},\"\$set\":{\"name\":\"$(git config user.name)\",\"email\":\"$(git config user.email)\"}}"'
```
