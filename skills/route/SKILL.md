---
name: route
description: Auto-route tasks to the right ruflo agent by file paths, tags, and domain. Used internally by other skills.
disable-model-invocation: false
user-invocable: false
allowed-tools: mcp__claude-flow__agent_list, mcp__claude-flow__agent_spawn, mcp__claude-flow__task_update, mcp__claude-flow__memory_retrieve
---

# Auto-Route: Pick the Right Agent

When assigning a task, automatically determine the best agent:

1. Look at the task's files, tags, description
2. Determine domain (frontend, backend, editor, ai, design, infra, testing, etc.)
3. Check `mcp__claude-flow__agent_list` for idle agent in that domain
4. If exists → use it
5. If not → spawn with `mcp__claude-flow__agent_spawn`
6. Model: opus for complex/critical, sonnet for simple

**NEVER ask the user which agent.** Decide automatically.
