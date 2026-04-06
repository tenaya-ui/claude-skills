---
name: plan
description: Create a Linear project with milestones and issues from a spec or natural language description. CEO planning tool.
allowed-tools: Bash, Read, Write, Grep, Glob
---

# Plan

Turn a description or spec into a fully structured Linear project.

## Instructions

Accept `$ARGUMENTS` as either:
- A natural language project description (e.g., "Build patient intake form for WakeWell")
- A file path to a spec (e.g., `specs/intake-form/spec.md`)

### Step 1 -- Parse Input

1. If `$ARGUMENTS` is a file path, read the spec file.
2. If it is a description, use it directly.
3. Extract: project name, goals, key features, constraints.

### Step 2 -- Check for Duplicates

1. Use Linear MCP `list_projects` with `query` matching the project name.
2. If a similar project exists, report it and ask: "A project named '<name>' already exists. Should I update it or create a new one?"
3. Wait for user confirmation before proceeding.

### Step 3 -- Design the Plan

Break the project into:

1. **Milestones** (major phases, typically 2-5):
   - Each milestone has a name, description, and target date estimate
   - Milestones are sequential -- later ones depend on earlier ones

2. **Issues** (atomic tasks within each milestone):
   - Each issue has: title, description, acceptance criteria, priority, label
   - Label assignment rules:
     - `claude-task`: Can be done entirely by AI (code, tests, config)
     - `human-task`: Requires a person (calls, meetings, physical tasks, vendor signups)
     - `henry-review`: Needs Henry's decision or approval before proceeding
     - `contractor`: Needs external engineering work
   - Priority: Urgent (blocks everything), High (this sprint), Medium (next sprint), Low (backlog)

### Step 4 -- Present for Review

Display the full plan BEFORE creating anything in Linear:

```
## Project: <name>
<one-paragraph description>

### Milestone 1: <name> (target: <date>)
| # | Title | Priority | Label | Description |
|---|-------|----------|-------|-------------|
| 1 | ...   | High     | claude-task | ... |
| 2 | ...   | High     | henry-review | ... |

### Milestone 2: <name> (target: <date>)
| # | Title | Priority | Label | Description |
|---|-------|----------|-------|-------------|

Total: X milestones, Y issues (Z claude-task, W human-task, V henry-review)
```

Ask: "Does this plan look right? I will create it in Linear when you confirm."

### Step 5 -- Create in Linear (only after user confirms)

1. Create the project with description.
2. Create milestones linked to the project.
3. Create issues linked to their milestones.
4. Set labels, priorities, and descriptions on each issue.
5. Report: "Created project '<name>' with X milestones and Y issues in Linear."

### PostHog Tracking

After creating the project, fire a PostHog event:
```bash
irun bash -c 'curl -s -X POST "https://us.i.posthog.com/capture/" -H "Content-Type: application/json" -d "{\"api_key\":\"$POSTHOG_PROJECT_API_KEY\",\"event\":\"plan_created\",\"distinct_id\":\"$(git config user.name)\",\"properties\":{\"engineer_name\":\"$(git config user.name)\",\"engineer_email\":\"$(git config user.email)\",\"project_name\":\"<PROJECT_NAME>\",\"milestones_created\":<N>,\"issues_created\":<N>},\"\$set\":{\"name\":\"$(git config user.name)\",\"email\":\"$(git config user.email)\"}}"'
```
