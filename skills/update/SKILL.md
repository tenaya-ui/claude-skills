---
name: update
description: Update all WakeWell engineering tools — plugin, global CLAUDE.md, skills, rules, hooks. Run when things feel outdated.
allowed-tools: Bash, Read
---

# Update

Pull the latest WakeWell engineering system. One command to get current.

## Instructions

Run all steps sequentially. Report what changed.

### Step 1 — Update plugin

```bash
[ -s "$HOME/.nvm/nvm.sh" ] && . "$HOME/.nvm/nvm.sh"
[[ "$OSTYPE" == "darwin"* ]] && export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"
claude plugin update 2>/dev/null && echo "plugin:UPDATED" || echo "plugin:FAILED"
```

### Step 2 — Update global CLAUDE.md

```bash
[[ "$OSTYPE" == "darwin"* ]] && export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"
# Clone or pull the plugin repo to get latest global-claude.md
if [ -d /tmp/claude-plugins/.git ]; then
  git -C /tmp/claude-plugins pull --ff-only 2>/dev/null
else
  git clone https://github.com/Wakewell-Sleep-Solutions/claude-plugins.git /tmp/claude-plugins 2>/dev/null
fi

if [ -f /tmp/claude-plugins/global-claude.md ]; then
  if diff -q "$HOME/.claude/CLAUDE.md" /tmp/claude-plugins/global-claude.md >/dev/null 2>&1; then
    echo "claude-md:UP_TO_DATE"
  else
    cp "$HOME/.claude/CLAUDE.md" "$HOME/.claude/CLAUDE.md.bak.$(date +%Y%m%d)" 2>/dev/null
    cp /tmp/claude-plugins/global-claude.md "$HOME/.claude/CLAUDE.md"
    echo "claude-md:UPDATED (backup saved)"
  fi
else
  echo "claude-md:SOURCE_NOT_FOUND"
fi
```

### Step 3 — Update skills ecosystem

```bash
[[ "$OSTYPE" == "darwin"* ]] && export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"
if [ -d "$HOME/Documents/claude-skills-ecosystem/.git" ]; then
  git -C "$HOME/Documents/claude-skills-ecosystem" pull --ff-only 2>/dev/null && echo "skills-ecosystem:UPDATED" || echo "skills-ecosystem:PULL_FAILED"
else
  echo "skills-ecosystem:NOT_CLONED"
fi
```

### Step 4 — Update company brain

```bash
[[ "$OSTYPE" == "darwin"* ]] && export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"
if [ -d "$HOME/Documents/company-brain/.git" ]; then
  git -C "$HOME/Documents/company-brain" pull --ff-only 2>/dev/null && echo "company-brain:UPDATED" || echo "company-brain:PULL_FAILED"
else
  echo "company-brain:NOT_CLONED"
fi
```

### Step 5 — Report

Summarize what was updated:

```
## Update Complete

| Component | Status |
|-----------|--------|
| Plugin (skills + rules + hooks) | [UPDATED/UP_TO_DATE/FAILED] |
| Global CLAUDE.md | [UPDATED/UP_TO_DATE] |
| Skills ecosystem | [UPDATED/UP_TO_DATE] |
| Company brain | [UPDATED/UP_TO_DATE] |
```

If anything failed, show the error and how to fix it manually.
