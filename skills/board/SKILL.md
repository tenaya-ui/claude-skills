---
name: board
description: Show Kanban task board from ruflo with status, agents, and progress.
user-invocable: true
allowed-tools: Read, Glob, Bash, mcp__claude-flow__task_list, mcp__claude-flow__task_summary, mcp__claude-flow__agent_list, mcp__claude-flow__agent_status, mcp__claude-flow__progress_summary
argument-hint: "[feature-name]"
---

# Task Board

## Step 1: Gather data (parallel)
- `mcp__claude-flow__task_list` — all tasks
- `mcp__claude-flow__agent_list` — all agents
- Check `.claude/specs/` for active specs

If `$ARGUMENTS` provided, filter tasks by that tag/feature.

## Step 2: Render

```
┌──────────────────────────────────────────────────────────────────┐
│  📋 TASK BOARD                                                    │
├──────────────────────────────────────────────────────────────────┤
│  BACKLOG (X)           IN PROGRESS (X)        DONE (X)           │
│  ──────────────        ────────────────        ──────────        │
│  🔴 [crit] Name        🔨 Name → agent        ✅ Name            │
│  🟠 [high] Name                               ✅ Name            │
│  🟡 [norm] Name                                                 │
├──────────────────────────────────────────────────────────────────┤
│  Progress: ████████████░░░░░░░░ 60% (6/10)                      │
│  🤖 Agents: [list with status]                                   │
│  ➡️  Next: [task] — /work to start | /execute for fresh sessions  │
└──────────────────────────────────────────────────────────────────┘
```

Sort backlog: priority desc → dependency order. Show 🔒 for blocked tasks.
