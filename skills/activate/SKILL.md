---
name: activate
description: Activate a themed group of skills for a specific workstream. Usage: /activate ui, /activate seo, /activate marketing. Run /activate list to see all groups.
allowed-tools: Bash, Read
---

# Activate Skill Group

Enable a themed set of skills for focused work. Skills outside the group stay disabled to reduce context noise.

## Instructions

Accept `$ARGUMENTS` as the group name. If no argument or "list", show all groups.

### Available Groups

**Show this when user runs `/activate list` or `/activate` with no arguments:**

```
Available skill groups:

  /activate ui          — Frontend design, UI/UX, design systems, slides
  /activate seo         — SEO audits, local SEO, schema, programmatic, content
  /activate marketing   — Ads, email, content engine, CRO, competitor analysis
  /activate dental      — Practice management, sleep medicine, patient comms
  /activate security    — Deep OWASP, HIPAA, security scanning, compliance (beyond what /audit covers)
  /activate dev         — Architecture, TDD, debugging, code review, e2e testing
  /activate investor    — Pitch decks, financial models, outreach
  /activate devops      — Deploy, Docker, CI/CD, monitoring
  /activate research    — Deep research, web search, documentation lookup
  /activate swarm       — Multi-agent orchestration, parallel execution
  /activate all         — Enable everything (warning: high context load)
  /activate core        — Reset to core 28 only (default)

  /deactivate           — Disable all non-core skills (reset to default)
```

### Group Definitions

When activating a group, remove `disable-model-invocation: true` from these skills:

**ui:**
`frontend-design`, `ui-ux-pro-max`, `design-shotgun`, `frontend-slides`, `design-consultation`, `design-review`

**seo:**
`ai-seo`, `local-seo`, `programmatic-seo`, `seo-orchestrator`, `schema-markup`, `site-architecture`, `competitor-pages`, `page-cro`

**marketing:**
`ad-creative`, `business-email`, `content-engine`, `competitor-pages`, `page-cro`, `patient-comms`, `x-api`

**dental:**
`dental-practice`, `sleep-practice`, `patient-comms`, `healthcare-compliance`, `n8n-workflows`

**security:**
`cso`, `security`, `security-scan`, `healthcare-compliance`

**audit:**
`audit`, `cso`, `security`, `security-scan`, `healthcare-compliance`, `verification-loop`, `quality-dashboard`

**dev:**
`software-architecture`, `tdd-workflow`, `systematic-debugging`, `mcp-server-patterns`, `documentation-lookup`, `planning`, `verification-loop`, `pre-flight`

**investor:**
`investor`, `frontend-slides`

**devops:**
`land-and-deploy`, `setup-deploy`, `canary`, `benchmark`

**research:**
`research`, `documentation-lookup`, `data-scraper-agent`

**swarm:**
`ralph-team`, `brainstorming`

**all:**
Remove `disable-model-invocation` from ALL skills.

**core:**
Add `disable-model-invocation` to everything EXCEPT: `start-task`, `ship`, `status`, `investigate`, `review`, `audit`, `spec`, `plan`, `office-hours`, `quality-dashboard`, `friction-log`, `onboard`, `update`, `cso`, `using-superpowers`, `careful`, `browse`, `qa`, `think`, `retro`, `design-consultation`, `design-review`, `dental-practice`, `sleep-practice`, `patient-comms`, `healthcare-compliance`, `tdd-workflow`, `ralph-team`

### How to Activate

For each skill in the group, run:
```bash
SKILL_FILE="$HOME/.claude/skills/<skill-name>/SKILL.md"
if [ -f "$SKILL_FILE" ]; then
  sed -i '' '/disable-model-invocation/d' "$SKILL_FILE"
  echo "  Activated: <skill-name>"
fi
```

### How to Deactivate (reset to core)

For each skill NOT in the core list, run:
```bash
SKILL_FILE="$HOME/.claude/skills/<skill-name>/SKILL.md"
if [ -f "$SKILL_FILE" ] && ! grep -q "disable-model-invocation" "$SKILL_FILE"; then
  sed -i '' '/^---$/a\
disable-model-invocation: true' "$SKILL_FILE"
  echo "  Deactivated: <skill-name>"
fi
```

### Report

After activating, show:
```
Activated group: <group>
Skills enabled: <list>
Total active skills: <count>

To reset: /activate core
```
