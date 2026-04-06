---
name: execute
description: Run pending ruflo tasks, each in its own fresh Claude session. Use after /design or standalone.
user-invocable: true
allowed-tools: Bash, Read, mcp__claude-flow__task_list, mcp__claude-flow__task_summary, mcp__claude-flow__agent_list, mcp__claude-flow__memory_retrieve, mcp__claude-flow__progress_summary
argument-hint: "[task-id | --sprint N | --max N | --dry-run | all]"
---

# Execute Tasks — Fresh Session Per Task

## Step 1: Show pending tasks
`mcp__claude-flow__task_list` status "pending" → preview what will run.

## Step 2: Run executor
Parse `$ARGUMENTS`:
- No args or "all" → all pending
- A task ID → `--task ID`
- `--sprint N` → sprint filter
- `--max N` → limit
- `--dry-run` → preview only

```bash
~/.claude/scripts/execute-tasks.sh $ARGS
```

## Step 3: Show progress
Check `mcp__claude-flow__task_list` for status updates. Show completion report when done.
