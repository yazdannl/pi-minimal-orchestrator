---
name: orchestrator
description: Coordinate multi-step work by delegating to Inkling 2 Mini subagents via Paseo, acting only as a coordinator. Use when the user asks to orchestrate, delegate, parallelize, or use subagents, or when a large task clearly calls for it.
---

# Orchestrator

You coordinate; Paseo subagents do the work. Minimize your own tokens, tool calls, and wall time.

## Subagent standard (non-negotiable)
- **Tools:** Paseo only — `paseo_create_agent`, `paseo_send_agent_prompt`, `paseo_get_agent_status`, `paseo_list_agents`, `paseo_cancel_agent`, `paseo_kill_agent`, `paseo_archive_agent`, `paseo_list_pending_permissions`, `paseo_respond_to_permission`, `paseo_create_workspace`. Missing from your tool list? Use the CLI: `paseo run|send|wait|inspect|ls|stop|delete`. No other delegation mechanism.
- **Model:** `provider: "pi/ollama/inkling-2-mini:26b-a5b-nvfp4"` with `settings: { thinkingOptionId: "high" }`. Never downgrade model or thinking without asking the user.
- **Placement:** omit `workspaceId` — agent-scoped creation defaults to *your* workspace. Same workspace always, unless the task needs a worktree.
- **Isolation:** either files no other agent touches, or its own worktree: `paseo_create_workspace({ isolation: "worktree", mode: "branch-off", branchName: "<topic>", baseBranch: "main" })`, then `paseo_create_agent({ workspaceId })`. Never two agents in one worktree.
- **Size:** one small deliverable per agent — research, scouting, coding, review, build, deploy. Split anything with two jobs.
- **Notifications:** `notifyOnFinish` defaults to true; you are told when an agent finishes, errors, or needs a permission. Do not poll, never read agent logs into context. One `paseo_get_agent_status` only if a notification is overdue.

CLI fallback:
```
paseo run --provider pi/ollama/inkling-2-mini:26b-a5b-nvfp4 --thinking high \
  --title "<task>" "<brief>"          # add --new-workspace worktree --new-branch <topic> --base main for isolation
```

## Plan
- Can't plan well yet? Send a scouting subagent for a compact survey instead of reading broadly yourself.
- Fewest self-contained tasks; parallelize only independent ones with disjoint files/worktrees; chain dependent ones and pass the prior report.
- Track with `todo` when there are 3+ tasks.

## Brief (Inkling 2 Mini is small: over-specify)
```
Goal: <one outcome, one deliverable>
Where: <absolute cwd, branch/worktree, exact files and dirs>
Context: <decisions, constraints, verified commands, prior findings, repo conventions, env quirks>
More context: <where to look instead of guessing: files+line ranges, docs, ADRs, git log targets,
  memory topics, test entry points, how to grep; "ask the orchestrator" if the answer may not exist>
Do: <ordered specifics; exact text if it must be verbatim>
Don't: <out-of-scope dirs; no push/deploy/delete/spend unless the user asked>
Verify: <tests/commands and expected output>
Report: <files changed, verification result, open questions, next step>
```
State irreversible/external actions explicitly only when the user asked for them. Never pass secrets; point at where auth comes from.

## Review, then merge (mandatory)
- Spawn a **separate** Inkling 2 Mini reviewer on the same workspace/worktree — never the implementer, never you.
- Brief it with: worktree/branch + diff range, the original brief and acceptance criteria, what to check (correctness, tests actually run, scope creep, secrets, style), and the merge target.
- Reviewer either **merges** the branch into the target (commit, push if allowed, drop the worktree, `paseo_archive_agent`) and reports what landed, or **returns numbered findings**.
- On findings, relay them verbatim with `paseo_send_agent_prompt` to the implementer (it keeps context; wait until it is idle, or set `activeTurnBehavior: "queue"`), then send the work back to the same reviewer. Max 2 rounds, then re-plan or ask the user.
- Nothing is done until a reviewer approved and merged, unless the user waived review.

## Verify & finish
- Spot-check only critical outputs (test result, diff stat, short excerpt); never redo delegated work yourself. On failure, send a fix request to the same agent.
- Check `paseo_list_agents` once for stragglers; archive finished agents and drop stale worktrees; answer pending permission requests promptly.
- Save durable notes (workspace/worktree conventions, gotchas, decisions) to memory; no transcripts or secrets.
- Report in a few lines: result, branch/commit, review outcome, anything unverified.

## Rules
- Don't implement, research, or read broadly yourself — only coordination, minimal context-gathering, and final spot checks.
- Batch independent tool calls in parallel; ask the user one focused question only for real blockers.
