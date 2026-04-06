---
name: onboard
description: Explain the codebase, architecture, and workflow to a new team member. Reads all CLAUDE.md files, project structure, and key files.
allowed-tools: Read, Grep, Glob, Bash
---

# Onboard

Explain everything a new team member or AI session needs to know.

## Instructions

### Step 0 -- Verify Engineer Identity (MANDATORY)

Run these checks before anything else:

1. `git config user.name` — if empty or looks like a machine name (e.g., "macbook", "user"), STOP and ask:
   ```
   Your git identity is not set. Run these two commands:
   git config --global user.name "Your Full Name"
   git config --global user.email "your@email.com"
   ```
   Do NOT proceed until both are set. All quality tracking depends on this.

2. `git config user.email` — if empty, same instructions above.

3. `/opt/homebrew/bin/gh auth status` — if not authenticated, ask them to run `gh auth login` and follow the browser flow.

4. Confirm: "You are **[name]** ([email]). GitHub auth: **[status]**. This is how the system tracks your work."

### Step 1 -- Read the Foundation

1. Read the project root `CLAUDE.md`.
2. Find and read all per-directory `CLAUDE.md` files: search for `**/CLAUDE.md` in the repo.
3. Read `package.json` for dependencies, scripts, and project metadata.
4. Read the main entry point (typically `src/index.ts` or `src/main.ts`).
5. Read `tsconfig.json` or equivalent config.
6. Check for `.claude/` directory and read any skill files.

### Step 2 -- Explain the Project

Present the following sections:

#### 1. What This Project Does
One paragraph. What problem it solves, who uses it, what it connects to.

#### 2. Architecture Overview
- High-level structure (monolith, microservices, serverless, etc.)
- Key directories and what they contain
- Data flow: where data comes in, how it is processed, where it goes out
- External dependencies (APIs, databases, services)

#### 3. Key Files
List the 10 most important files with a one-line description of each:
```
src/index.ts -- Entry point, starts the server
src/routes/claims.ts -- ClaimMD insurance claim submission
...
```

#### 4. Build, Test, and Deploy
```
Build:  <command>
Test:   <command>
Lint:   <command>
Deploy: <command or process>
```

#### 5. The Workflow
Explain the team's development workflow:
1. Check Linear for available issues (`/status`)
2. Claim an issue (`/start-task WAK-XX`)
3. Implement the feature/fix
4. Ship it (`/ship`)
5. Audit if needed (`/audit WAK-XX`)

#### 6. Common Gotchas
List things that trip people up:
- Environment setup issues
- Common error patterns and their fixes
- Files that are sensitive to changes (high blast radius)
- Things that look wrong but are intentional

#### 7. Domain Knowledge
Point to relevant Obsidian topics for domain context:
- "For sleep medicine workflow, search Obsidian for 'sleep medicine workflow'"
- "For ClaimMD field mappings, search Obsidian for 'ClaimMD'"
- "For GHL pipeline details, search Obsidian for 'GHL pipeline'"

List the topics relevant to this specific project.

### PostHog Tracking

After completing the onboard presentation, fire a PostHog event:
```bash
irun bash -c 'curl -s -X POST "https://us.i.posthog.com/capture/" -H "Content-Type: application/json" -d "{\"api_key\":\"$POSTHOG_PROJECT_API_KEY\",\"event\":\"onboard_completed\",\"distinct_id\":\"$(git config user.name)\",\"properties\":{\"engineer_name\":\"$(git config user.name)\",\"engineer_email\":\"$(git config user.email)\",\"repo\":\"$(basename $(git rev-parse --show-toplevel 2>/dev/null))\",\"git_identity_was_set\":<true/false>,\"github_auth_was_set\":<true/false>,\"project\":\"<PROJECT_NAME>\"},\"\$set\":{\"name\":\"$(git config user.name)\",\"email\":\"$(git config user.email)\"}}"'
```
