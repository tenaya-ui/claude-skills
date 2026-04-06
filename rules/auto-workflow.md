# Auto-Workflow Rules (MANDATORY — cannot be skipped)

## The #1 Rule: NEVER SAY "DONE" WITHOUT SHIPPING

If you are about to say "done", "complete", "finished", "all set", "that's it", or ANY completion phrase:
1. STOP.
2. Run `git status`. Are there uncommitted changes? Unmerged branches?
3. If YES → run `/ship` RIGHT NOW before saying anything else.
4. If `/ship` fails → fix the error → run `/ship` again. Loop until it passes.
5. Only AFTER `/ship` passes AND code is on main → THEN you may report completion.

**This is the single most important rule.** Everything else is secondary. Claude sessions have repeatedly said "I'm done" with code sitting on unmerged branches. That work gets lost. NEVER AGAIN.

## Auto-Linear

EVERY task MUST have a Linear issue — no exceptions, including "quick fixes":
1. BEFORE writing any code: search Linear for an existing issue
2. If none exists: create one (title, description, `claude-task` label)
3. Set status to "In Progress" immediately
4. Post comments during work: what you're doing, what you found, decisions made
5. When `/ship` passes: update to "Done" with ship report

If Linear MCP is not available, note the issue details and tell the user to create it manually. But the work MUST be tracked.

## Auto-Audit (Closed Loop)

The `/ship` skill runs the Tier 1 audit automatically. But if `/ship` fails:
1. Read the EXACT error output
2. Fix the specific issue (don't guess — read the error)
3. Run `/ship` again
4. Repeat until ALL checks pass: secrets → PHI → tsc → eslint → tests
5. Do NOT skip any check. Do NOT say "it's probably fine."
6. If stuck after 3 attempts → run `/investigate` on the failing check

The audit loop is: ship → fail → fix → ship → fail → fix → ship → pass → merge → done.
NOT: ship → fail → "I'll fix that later."
