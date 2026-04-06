---
name: status
description: Pull all active Linear projects and in-progress issues. Summarize what's happening across the company.
allowed-tools: Bash, Read, Grep
---

# Status

Company-wide status report from Linear.

## Instructions

1. **Pull all active projects:**
   - Use Linear MCP `list_projects` to get all projects.
   - Filter for projects with status "started" or "planned".

2. **Pull all in-progress issues:**
   - Use Linear MCP `list_issues` with state filter for "In Progress".
   - Also pull issues with state "In Review" (these are in the audit pipeline).

3. **Group issues by project.**

4. **For each issue, display:**
   - Issue ID (e.g., WAK-42)
   - Title
   - Assignee (or "Unassigned")
   - Priority (Urgent / High / Medium / Low / None)
   - Labels (claude-task, human-task, henry-review, contractor)
   - Days in current status (calculate from status change date)

5. **Flag problems:**
   - **Stale:** Any issue in "In Progress" for more than 3 days -- flag as "[STALE]"
   - **Blocked:** Any issue with label "henry-review" -- flag as "[BLOCKED - needs Henry]"
   - **Unassigned:** Any "In Progress" issue with no assignee -- flag as "[UNASSIGNED]"

6. **Summary section:**
   - Total active projects
   - Total in-progress issues
   - Total blocked issues
   - Total stale issues
   - Next available `Todo` issues ready to be claimed (list top 5)

7. **Format as a clean table:**

```
## Company Status Report

### Active Projects
| Project | Status | In Progress | In Review | Blocked |
|---------|--------|-------------|-----------|---------|

### In-Progress Issues
| ID | Title | Assignee | Priority | Days | Flags |
|----|-------|----------|----------|------|-------|

### Ready to Claim (Todo)
| ID | Title | Priority | Labels |
|----|-------|----------|--------|

### Alerts
- [list any stale, blocked, or unassigned items]
```
