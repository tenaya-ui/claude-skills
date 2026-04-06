# Swarm Architecture Rules

## Two Modes: Pick the Right One

### Mode 1: Agent Teams (real swarm — agents talk to each other)
Use when: agents need to coordinate, share discoveries, or depend on each other's work.
Requires: CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1 (enabled in settings.json)

### Mode 2: Parallel Agents (fast batch — no coordination needed)
Use when: tasks are fully independent (e.g., 5 separate bug fixes in unrelated files).
Uses: Agent tool with run_in_background: true

**Default to Mode 1 for any task where agents produce code that other agents consume.**

---

## Mode 1: Agent Teams Protocol

### Setup
```
1. TeamCreate → creates team + shared task list
2. Spawn teammates via Agent tool with team_name + name
3. Create tasks via TaskCreate (teammates claim tasks)
4. Teammates communicate via SendMessage (by name, peer-to-peer)
5. Orchestrator monitors, resolves blockers, merges results
6. Shutdown teammates when done
```

### Task Dependency Pattern
```
TaskCreate: "Build autoClaimBridgeService.js" → owner: builder, status: pending
TaskCreate: "Write tests for autoClaimBridgeService" → owner: tester, status: blocked
  blocked_by: "Build autoClaimBridgeService.js"

Builder completes → marks task done → tester's task unblocks
Tester sends: "builder, what does runAutoClaimBridge return?"
Builder responds with exact signature
Tester writes tests against REAL implementation
```

### Communication Rules for Teammates
- When you finish a file, SendMessage to any teammate who depends on it
- Include: file path, exported function names, return shapes
- If you need another teammate's output, SendMessage and ask — don't guess
- Mark your task done IMMEDIATELY when finished, so blocked tasks unblock
- Check TaskList after completing each task to find next available work

### Team Roles
| Role | Responsibility | Tools |
|------|---------------|-------|
| lead | Decompose tasks, resolve blockers, verify integration | All |
| builder | Create services, migrations | Write, Edit, Read, Bash |
| router | Create routes, wire server.js | Write, Edit, Read |
| tester | Write tests AFTER reading actual implementations | Write, Read, Bash |
| integrator | Wire everything, run full test suite, fix gaps | All |

---

## Mode 2: Parallel Agents Protocol

### When to Use
- Tasks touch completely separate files with no imports between them
- Each agent's output is self-contained
- Speed matters more than coordination

### Phased Execution (required even for parallel agents)

```
Phase 1: Foundation (foreground agents — WAIT for completion)
  Create core services, migrations
  Orchestrator reads outputs, extracts contracts

Phase 2: Dependents (background agents — include Phase 1 contracts in prompt)
  Create routes, cron jobs, tests
  Each prompt includes: "The service exports: functionA(x,y) → {a,b,c}"

Phase 3: Integration (orchestrator)
  Verify wiring, run test suite, fix mismatches
```

### Contract Injection
After Phase 1 completes, orchestrator MUST extract and inject contracts:
```
"Read /path/to/service.js. It exports:
- getUnbilledProcedures(orgId, options) → [{ patientNum, procedures }]
- assessProcedureReadiness(proc, orgId) → { ready: bool, reasons: string[] }
- runAutoClaimBridge(orgId) → { proceduresScanned, claimsCreated, skipped, ... }
Your tests must match these EXACT signatures and return shapes."
```

---

## Agent Preamble (inject into ALL agent prompts, both modes)

```
## PROJECT CONSTRAINTS

### Code
- Max 300 lines per file. Split if needed.
- CommonJS: require(), not import. module.exports = {}.
- DB: const { pool, TABLE_PREFIX } = require('../db/client')
- Logger: const { logger } = require('../utils/logger')
- Parameterized queries ($1, $2). NEVER interpolate.
- All functions accept organizationId (default = 1).
- HIPAA: NEVER log patient names, DOB, SSN, insurance IDs.
- No hardcoded secrets. Use process.env.KEY_NAME.

### Files
- Services: src/services/<name>.js
- Routes: src/routes/<name>.js — Express router, requireAuth
- Migrations: src/db/migrations/<name>.js — idempotent
- Tests: tests/{unit,services,integration}/<name>.test.js

### Tests
- jest.mock BEFORE require:
  jest.mock('../../src/db/client', () => ({ pool: { query: jest.fn() }, TABLE_PREFIX: 'rcm_' }))
- Test names = requirements: it('rejects claims over $15,000')
- async functions → async tests with await
- READ source files before writing tests. NEVER guess signatures.
```

---

## Anti-Patterns (from real failures)

| Failure | Root Cause | Fix |
|---------|-----------|-----|
| Tests had wrong function signatures | Test agent ran parallel with impl agent | Mode 1: tester waits for builder. Mode 2: Phase 2 after Phase 1 |
| `checkCachedEligibility` vs `checkEligibilityWithCache` | Agent guessed export name | Include exact exports in prompt or use SendMessage to ask |
| `result.route` vs `result.category` | Test assumed return shape | Specify exact return type: `→ { claimId, score, category }` |
| Missing DB mock caused DATABASE_URL crash | Test didn't mock db/client | Preamble mandates mock pattern |
| Agent called `processEraAutoPosting` which didn't exist | Wiring agent assumed function name | Integration agent reads actual exports before wiring |

---

## Decision Tree

```
"Deploy N agents to do X"
  ↓
Do agents produce code that other agents import/test/wire?
  YES → Mode 1 (Agent Teams) or Mode 2 with phases
  NO  → Mode 2 (parallel, all background)
  ↓
Are there more than 2 dependency layers?
  YES → Mode 1 (Agent Teams — real-time messaging)
  NO  → Mode 2 with 2 phases is fine
```
