# Commit Style, Push/PR/Merge, Blame Protocol, and Long-Running Tasks
# Moved from global CLAUDE.md — all git workflow detail lives here.

## Commit Style
- **Always bisect commits.** Every commit = one logical change. Each commit independently understandable and revertable.
- When staging files, use specific filenames (`git add file1 file2`) — never `git add .` or `git add -A`.
- Examples of good bisection:
  - Rename/move separate from behavior changes
  - Test infrastructure separate from test implementations
  - Mechanical refactors separate from new features
  - Cleanup commits separate from feature commits

## Push, PR, Merge & Deploy After Every Change (NO EXCEPTIONS)
We switch sessions constantly. Unpushed/unmerged work gets lost. Every change must reach `main` before the session ends.

### For Henry (repo owner — full merge access):
1. **Commit** with bisected commits (per Commit Style rule)
2. **Push** immediately — `git push` (or `git push -u origin <branch>` if new branch)
3. **Create PR** — `/opt/homebrew/bin/gh pr create --fill` (use full path; `gh` not on default PATH)
4. **Merge PR** — `/opt/homebrew/bin/gh pr merge --squash --delete-branch` (or `--merge` for multi-commit PRs)
5. **Deploy** if the project has a deploy step (check project CLAUDE.md)
6. **Verify** the change is on `main`: `git checkout main && git pull`

### For contractors (no merge access):
1. Commit and push to a feature branch
2. Create PR with `/opt/homebrew/bin/gh pr create --fill`
3. **STOP.** Do not merge. Assign the PR to Henry for review.
4. Update the Linear issue with the PR link

### Rules:
- The change isn't done until it's on `main`. A branch is not done. A PR is not done. Only merged = done.
- If CI/checks fail on the PR, fix them before merging. Never merge red.
- **`gh` CLI is at `/opt/homebrew/bin/gh`** — use the full path since it's not on the default shell PATH.
- **Lesson:** Multiple sessions of work have been lost because changes were committed locally but never pushed, or pushed to a branch but never merged, before switching sessions.

## Blame Protocol
- When a test or build fails, **never claim "not related to our changes" without proving it.**
- Required before attributing a failure to "pre-existing": (1) Run the same test on main and show it fails there too. (2) If it passes on main but fails on the branch — it IS your change. Trace the blame. (3) If you can't run on main, say "unverified — may or may not be related" and flag it as a risk.
- "Pre-existing" without receipts is a lazy claim. Prove it or don't say it.

## Long-Running Tasks
- When running tests, builds, deploys, or any long-running task — **poll until completion**. Use `sleep 180 && echo "ready"` + check in a loop every 3 minutes. Never switch to blocking mode and give up when the poll times out. Never say "I'll be notified when it completes" and stop checking — keep the loop going until the task finishes or the user tells you to stop.
- Report progress at each check (which tests passed, which are running, any failures so far). The user wants to see the run complete, not a promise that you'll check later.
