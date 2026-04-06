# Linear Workflow, Obsidian Triggers, Multi-Session Coordination

## Linear Structure
- **Projects** = initiatives | **Milestones** = phases | **Issues** = tasks | **Documents** = specs
- **Labels:** `claude-task` (purple), `human-task` (amber), `henry-review` (red), `contractor` (blue)
- **Statuses:** Backlog → Todo → In Progress → In Review → Done
- In Review = Tier 2 audit running. Cannot skip. If any check fails → back to In Progress.
- Done = audits passed, PR merged to main, deployed. Nothing is Done until on main.

## Session Start (MANDATORY)
1. `list_projects` → find "In Progress" projects
2. `list_issues` state "In Progress" for team "Wakewellnow" → find active work
3. Present: "Linear shows X projects, Y issues. Continue [issue] or start new?"
4. If user asks to work on something → search Linear first. Use existing issue or create one.

## Before Any Task
- Check Linear for existing issue. Assign to self, set "In Progress".
- If already assigned to someone else → skip it, pick another.

## After Completing Code
- Move to "In Review" → run `/audit` → post results to Linear
- ALL pass → commit → push → PR → merge → mark "Done"
- ANY fail → fix → rerun. Stay "In Review" until clean.
- Discovered new work → create Linear issues immediately.

## Before Creating Issues
- Search Linear with `query` for similar titles. Don't duplicate — update existing.

## Obsidian Triggers
- MCP: `search_notes` via MCPVault. BM25 keyword search.
- Search when encountering: vendor names (ClaimMD, GHL, Open Dental), domain concepts (OON insurance, FMCSA, PHI), infrastructure (Azure, Key Vault), business workflows (billing, sleep medicine).
- NEVER search for: task status, project plans, code patterns, git history.
- If facts are stale → update or delete the Obsidian file.

## Multi-Session Coordination
1. **Claim before work.** Assign issue to self. If assigned → skip.
2. **Search before create.** No duplicate issues.
3. **Update immediately.** Mark Done when merged, not at session end.
4. **One issue per session.** Claim 1, finish, merge, then claim next.
5. **Branch naming from Linear.** Use `gitBranchName` field.

## During/After Work
- Complete task → mark Done immediately. Plan changes → update Linear document.
- New work → search then create issues. Behavioral lesson → add to CLAUDE.md.
- After: commit → push → PR → merge → deploy. No issue left "In Progress" if merged.
