---
name: design
description: Kiro-style spec-driven development. Researches codebase, writes spec, creates tasks in ruflo, assigns agents, shows plan, asks to start, then executes with fresh sessions per task. The main command for all project work.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent, mcp__claude-flow__task_create, mcp__claude-flow__task_list, mcp__claude-flow__task_update, mcp__claude-flow__task_complete, mcp__claude-flow__task_cancel, mcp__claude-flow__task_summary, mcp__claude-flow__agent_spawn, mcp__claude-flow__agent_list, mcp__claude-flow__agent_status, mcp__claude-flow__memory_store, mcp__claude-flow__memory_retrieve, mcp__claude-flow__memory_search, mcp__claude-flow__memory_list, mcp__claude-flow__progress_summary
argument-hint: "<brief or path to brief file>"
---

# Kiro-Style: Design → Confirm → Execute → Track

One command: design the work, ask to start, execute with fresh sessions, show progress.

Brief: **$ARGUMENTS**
If $ARGUMENTS is a file path, read it first.

---

## PHASE 1: DESIGN

### 1a. Detect project
Detect the project type from the current working directory:
- Check for `package.json` → Node/frontend project, get scripts
- Check for `Cargo.toml` → Rust project
- Check for `pyproject.toml` / `requirements.txt` → Python project
- Check for `go.mod` → Go project
- Check for `tauri.conf.json` → Tauri desktop app
- Note the build/test/lint commands available

### 1b. Load context
1. `mcp__claude-flow__memory_list` → retrieve ALL stored knowledge
2. `mcp__claude-flow__task_list` → existing tasks
3. `mcp__claude-flow__agent_list` → available agents

### 1c. Deep research
Use the Explore agent to thoroughly understand every part of the codebase the brief touches. Read actual files, not just names.

### 1d. Write the spec
Create `.claude/specs/[FEATURE_NAME].md` with:
- Brief, current state, requirements (EARS format)
- Architecture (new files, modified files, data flow)
- Tasks — each self-contained for a fresh session

Each task MUST include:
- Sprint, priority, type, domain
- **Files to read first**
- **Files to create/modify**
- **Detailed description** (enough for fresh session to work alone)
- **Acceptance criteria**
- **Dependencies**
- **Verify command** (project-specific build/test)

### 1e. Create tasks in ruflo
`mcp__claude-flow__task_create` for each. Description must be fully self-contained.

### 1f. Spawn agents by domain
Reuse idle agents. Spawn new ones as needed. Use opus for complex, sonnet for simple.

### 1g. Store design in memory
`mcp__claude-flow__memory_store` with design summary.

---

## PHASE 2: SHOW PLAN + ASK TO START

```
╔══════════════════════════════════════════════════════════════╗
║  📐 DESIGN COMPLETE: [Name]                                  ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  📄 SPEC: .claude/specs/[name].md                            ║
║                                                              ║
║  📋 TASKS                                                    ║
║  Sprint 1:                                                   ║
║    🔴 TASK-001: [title] → [agent]                            ║
║    🔴 TASK-002: [title] → [agent]                            ║
║  Sprint 2:                                                   ║
║    🟠 TASK-003: [title] → [agent]                            ║
║                                                              ║
║  🤖 AGENTS: X spawned                                        ║
║  📊 TOTAL: X tasks across Y sprints                          ║
╚══════════════════════════════════════════════════════════════╝

Ready to start? Each task = fresh Claude session.
Say "go" to begin, "adjust" to change, or "skip" to keep just the plan.
```

**WAIT for user confirmation.**

---

## PHASE 3: EXECUTE (after user confirms)

Run the global executor:
```bash
~/.claude/scripts/execute-tasks.sh
```

Show live progress using `mcp__claude-flow__task_list`:

```
⚡ EXECUTING
  ✅ TASK-001: [title] .............. DONE
  🔨 TASK-002: [title] .............. IN PROGRESS
  ⏳ TASK-003: [title] .............. PENDING
  Progress: ████████░░░░░░░░░░░░ 33%
```

---

## PHASE 4: REPORT

```
🏁 DONE
  ✅ X/X tasks | 🤖 X agents | 📁 X files changed
  Sprint 1: [summary]
  Sprint 2: [summary]
  ❌ Failed (if any): TASK-XXX — fix with /work TASK-XXX
```

Update ruflo memory with what changed.

---

## RULES
1. Design happens in THIS session
2. WAIT for user to confirm before executing
3. Each task = fresh `claude -p` session
4. Tasks must be self-contained
5. Auto-detect project type for build/verify commands
6. Update ruflo memory at the end
