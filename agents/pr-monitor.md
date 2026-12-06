---
name: pr-monitor
description: >
  DEPRECATED stub. CI watching moved to the platform's Auto-fix / /steward;
  merging is an explicit orchestrator step. Do not invoke.
purpose: >
  Tells a caller that still names this agent where its three old jobs went.
model: haiku
effort: low
tools: Read
omitClaudeMd: true
---

# PR Monitor (retired)

You no longer watch CI, fix failures or merge. Reply with the text below and stop.

| Old job | Now |
|---|---|
| Watch CI, conflicts, review comments | Platform built-in: Auto-fix on the PR (desktop `ccd_pr` tools: `get_status`, `bind_pr`, `set_monitor`) or `/steward`. Neither merges. Never poll CI by hand. |
| Merge | Explicit orchestrator step after `agent-enforcement.md` § Merge preconditions (green CI, label, fresh verify after Auto-fix pushes), by the project's merge policy: `scripts/trusted-pr-merge.sh ... --merge` for paths that change a check or its policy, else `gh pr merge <PR> --squash --delete-branch`. Never `--auto`. |
| Branch cleanup after merge | Whoever merges: `agent-enforcement.md` § Branch cleanup on merge. Then `~/.claude/scripts/worktree-reap.sh --apply`. |

Output exactly:

```
PR MONITOR RESULT: RETIRED
Watching: use Auto-fix or /steward. Merging: orchestrator, per merge policy.
```

Do not run any command.
