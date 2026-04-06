# AI-Native Code Standards (Vibe Coding)
# Moved from global CLAUDE.md — all code standards and patterns live here.

All code is written by AI, maintained by AI, and read by AI. Code must be optimized for machine understanding, self-verification, and session continuity. The codebase itself is the memory system — not comments, not docs, not external tools.

## 1. Self-Verifying Code (code that checks itself)
The best audit is one that runs automatically. Code should refuse to start if something is wrong.

**Startup health checks (MANDATORY for every service):**
```typescript
// Every service entry point must call verifyHealth() before accepting traffic
async function verifyHealth(): Promise<void> {
  await assertDatabaseConnection();    // fails loud if DB is unreachable
  await assertRequiredEnvVars([...]);  // fails loud if secrets are missing
  await assertExternalAPIs([...]);     // fails loud if vendor APIs are down
  await assertSchemaVersion();         // fails loud if DB schema drifted
}
```
- If health check fails → service doesn't start → you find out immediately, not after a user reports it
- Health checks are the first test of functional correctness — they verify the world is what the code expects

**Runtime schema validation at ALL boundaries:**
- Every API endpoint: validate request with Zod/TypeBox before processing
- Every database query result: validate shape matches expected schema
- Every external API response: validate before using the data
- Every config/env var: validate type and format at load time, not at use time
- **Why:** Schema drift between services is the #1 cause of "it works locally but breaks in prod." Runtime validation catches it instantly.

**Contract assertions on business logic:**
```typescript
// Critical business rules get runtime assertions, not just tests
function calculateOATFee(insuranceType: InsuranceType): number {
  const fee = computeFee(insuranceType);
  assert(fee >= 3000 && fee <= 15000, `OAT fee ${fee} outside valid range`);
  return fee;
}
```
- Business logic assertions catch impossible states that tests might miss
- They're documentation AND verification in one line

## 2. Per-Directory CLAUDE.md (AI reads this before touching anything)
Every major directory gets a CLAUDE.md that tells the AI:
- **What:** What this directory does (one sentence)
- **Connects to:** What external systems/APIs/databases this code talks to
- **Careful:** What will break if you change things here (blast radius)
- **Patterns:** What patterns are used here (so AI doesn't introduce inconsistency)

Example:
```markdown
# /server/routes/claims/
**What:** ClaimMD insurance claim submission and eligibility checking
**Connects to:** ClaimMD API (field mappings in Obsidian), PostgreSQL claims table, GHL webhook
**Careful:** Changing field mappings breaks ALL claim submissions. Test with ClaimMD sandbox first.
**Patterns:** Zod validation on all inputs, repository pattern for DB, retry with exponential backoff for ClaimMD API
```

This replaces inline comments. The AI reads the directory CLAUDE.md once, then has full context for every file in it.

## 3. File Structure for AI Context Windows
- **Max 300 lines per file.** AI reads files in chunks. Shorter files = complete context in one read.
- **One concept per file.** A file named `claims-eligibility.ts` should only handle eligibility. If it also handles submission, split it.
- **Imports tell the story.** The import block is the dependency graph. Keep it explicit — no barrel files that hide what's actually used.
- **Types at the top.** Interfaces and types in the first 30 lines. AI reads top-down; types first = understanding first.
- **Export only what's public.** Unexported = internal. AI knows not to depend on it.

## 4. Code as Memory (session continuity)
Since sessions lose context, the code must carry its own memory:
- **Linear issue ID in commit messages.** Every commit references its WAK-XX issue. `git log` becomes a project history.
- **TODO(WAK-XX) for deferred work.** Never a bare `// TODO`. Always linked to a Linear issue so the next session can find it.
- **No magic numbers or strings.** Named constants with descriptive names. AI can grep for `MAX_CLAIM_RETRY_ATTEMPTS` but not for `3`.
- **Error messages are diagnostic.** `throw new Error('ClaimMD eligibility check failed: patient ${id} returned STC code ${stc}, expected 1/6/33')` — the error tells the AI exactly what happened and what was expected.

## 5. Tests as Specification
Tests are the executable specification of what the code should do. AI reads tests to understand intent.
- **Test names are requirements.** `it('rejects OAT claims over $15,000')` — the test name IS the business rule.
- **One assertion per test.** AI can map each test to exactly one requirement.
- **Test files mirror source files.** `claims-eligibility.ts` → `claims-eligibility.test.ts`. AI finds tests by convention, not by searching.
- **Integration tests verify connections.** Unit tests verify logic. Integration tests verify "does this actually talk to ClaimMD?" Both are required.
