---
name: run
description: Feature autopilot — plan and execute a single feature in the current session. Lighter than /design.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent, mcp__claude-flow__task_create, mcp__claude-flow__task_list, mcp__claude-flow__task_update, mcp__claude-flow__task_complete, mcp__claude-flow__agent_spawn, mcp__claude-flow__agent_list, mcp__claude-flow__memory_store, mcp__claude-flow__memory_retrieve
argument-hint: "<feature description>"
---

# Feature Autopilot (current session)

Brief: **$ARGUMENTS**

## Step 1: Research
Load ruflo memory. Explore codebase for relevant areas.

## Step 2: Plan
Create spec at `.claude/specs/`. Create tasks in ruflo. Spawn agents.

## Step 3: Execute all tasks
Work through each task: read → implement → verify → complete → next.

## Step 4: Report
Summary, build status, memory update.

No confirmations. Just does it.
