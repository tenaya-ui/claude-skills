# tenaya-skills

A Claude Code plugin bundling **48 engineering skills** and **7 workflow rules** for end-to-end product development: planning, spec writing, building, browser-based QA, design review, security audits, shipping, and post-deploy monitoring.

Combines the WakeWell engineering workflow (audit, ship, start-task, status, cso, review, plan, onboard, friction-log, office-hours, quality-dashboard, spec, update, activate) with the broader gstack/ruflo skill ecosystem (browse, qa, design, build, investigate, canary, retro, and more).

## Install

```bash
claude plugin add tenaya-ui/claude-skills
```

That's it. On next Claude Code restart the skills become available as slash commands.

## What's included

### Planning & specs
- `/plan` — create a Linear project with milestones + issues from a spec or natural-language description
- `/spec` — write a feature spec with acceptance criteria, data models, API contracts, tasks
- `/design` — Kiro-style spec-driven development: research → spec → tasks → assign → execute
- `/run` — feature autopilot for a single feature in the current session
- `/autoplan` — auto-review pipeline (CEO + design + eng review with decision principles)
- `/office-hours` — YC-style six forcing questions to validate if a project is worth building
- `/plan-ceo-review` — founder-mode plan review, rethink the 10-star product
- `/plan-design-review` — designer's eye plan review, rate each dimension 0–10
- `/plan-eng-review` — eng manager plan review — architecture, data flow, edge cases

### Build & check
- `/build` — auto-detect project type, run the full build pipeline
- `/check` — quick typecheck/compile (faster than full build)

### QA & design review
- `/browse` — fast headless browser for QA testing and site dogfooding
- `/gstack` — the core gstack browser tool
- `/qa` — systematically QA + iteratively fix bugs with atomic commits
- `/qa-only` — report-only QA with health score, screenshots, repros — no fixes
- `/design-consultation` — full design system + font/color preview pages, writes DESIGN.md
- `/design-review` — designer's eye QA for visual inconsistency, spacing, hierarchy, AI slop
- `/setup-browser-cookies` — import real Chromium cookies into headless browse session
- `/benchmark` — performance regression detection with Core Web Vitals baselines

### Security & review
- `/audit` — full Tier 2 audit: functional, security, quality, supply chain, compliance
- `/cso` — Chief Security Officer mode: OWASP Top 10 + HIPAA audit
- `/review` — cross-model code review via OpenAI Codex CLI
- `/codex` — OpenAI Codex CLI wrapper (review, challenge, consult modes)
- `/investigate` — systematic root-cause debugging (investigate → analyze → hypothesize → fix)

### Shipping & deploy
- `/ship` — full release pipeline: sync, Tier 1 audit, commit, push, PR, merge
- `/land-and-deploy` — post-ship: merge PR, wait for CI, verify production via canary
- `/setup-deploy` — configure deployment settings (Fly/Render/Vercel/Netlify/etc.)
- `/canary` — post-deploy canary monitoring for regressions
- `/document-release` — post-ship docs update (READMEs, CHANGELOG, CLAUDE.md)

### Team & status
- `/status` — all active Linear projects and in-progress issues
- `/start-task` — claim a Linear issue, create branch, set In Progress
- `/board` — Kanban task board from ruflo with status, agents, progress
- `/onboard` — explain codebase, architecture, workflow to new team members
- `/retro` — weekly engineering retrospective with per-person breakdown
- `/quality-dashboard` — engineering quality metrics, error rates, trends
- `/friction-log` — CEO taste tool, document every friction point as a narrative

### Execution
- `/work` — pick next task from ruflo, execute in current session
- `/execute` — run pending ruflo tasks each in its own fresh Claude session
- `/sprint` — execute ALL pending ruflo tasks with verification between each
- `/route` — auto-route tasks to the right ruflo agent by paths, tags, domain

### Safety
- `/careful` — warn before destructive commands (rm -rf, DROP TABLE, force-push)
- `/freeze` — restrict file edits to a directory
- `/unfreeze` — clear the freeze boundary
- `/guard` — full safety mode (/careful + /freeze combined)

### Meta
- `/activate` — activate a themed group of skills for a workstream
- `/update` — update plugin, CLAUDE.md, skills, rules, hooks
- `/gstack-upgrade` — upgrade gstack to latest version

## Rules

The plugin also installs 7 workflow rules to `~/.claude/rules/`:

- `audit-pipeline.md` — Tier 1 (every commit) + Tier 2 (merge gate) checklists
- `auto-workflow.md` — auto-Linear, auto-audit, auto-ship mechanical rules
- `code-standards.md` — AI-native code patterns, health checks, Zod validation, contract assertions
- `commit-and-merge.md` — bisect commits, push/PR/merge/deploy protocol, blame protocol
- `linear-workflow.md` — Linear triggers, Obsidian triggers, multi-session coordination
- `swarm-prompting.md` — Agent Teams and parallel-agent swarm protocols
- `verification.md` — after-task verification requirements

## Credits

Built on top of:
- [Wakewell-Sleep-Solutions/claude-plugins](https://github.com/Wakewell-Sleep-Solutions/claude-plugins) — WakeWell engineering workflow
- gstack / ruflo — browser automation and task orchestration ecosystem

## License

MIT
