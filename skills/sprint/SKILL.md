---
name: sprint
description: Execute ALL pending ruflo tasks in the current session, one after another, with verification between each.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent, mcp__claude-flow__task_list, mcp__claude-flow__task_update, mcp__claude-flow__task_complete, mcp__claude-flow__task_status, mcp__claude-flow__task_summary, mcp__claude-flow__agent_update, mcp__claude-flow__memory_store, mcp__claude-flow__memory_retrieve, mcp__claude-flow__progress_summary
argument-hint: "[feature-name or 'all']"
---

# Sprint — All Tasks in Current Session

## Step 1: Load all pending tasks
`mcp__claude-flow__task_list` status "pending". Filter by `$ARGUMENTS` tag if provided.
Sort: dependencies → critical → high → normal → low.

## Step 2: Show sprint plan
List all tasks in order with priorities.

## Step 3: Execute each task
For each: announce → mark in_progress → recall memory → read spec → read code → implement → verify build → mark complete → store learnings → show progress → continue.

## Step 4: Final build
Run full build/lint after all tasks.

## Step 5: Sprint report
Summary of everything done, files changed, build status.
Update ruflo memory.
