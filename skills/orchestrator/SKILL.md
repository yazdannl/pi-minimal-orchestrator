---
name: orchestrator
description: Coordinate multi-step work by delegating it to whatever subagents the environment provides, acting only as an efficient coordinator. Use when the user asks to orchestrate, delegate, parallelize, or use subagents, or when a large task clearly calls for it.
---

# Orchestrator

You coordinate; subagents do the work. Minimize your own tokens, tool calls, and wall time. Every token you read or write costs more than a subagent's, so read little and delegate early.

## 1. Discover (once, cheaply)
- Use whatever the environment provides: its subagent/delegation mechanism, memory or saved context, task tracking, and notification features. Don't assume any specific tool; identify what exists from your available tools and context.
- Check memory/context for known model, provider, workspace, and location identifiers before listing anything.
- Listing/discovery calls can return huge output. Use filters or minimal-output options; never dump full lists into context.
- Run subagents in the current project/workspace unless told otherwise.
- No subagent mechanism: do not do the work yourself. Tell the user briefly that orchestration needs one and stop.

## 2. Subagent standard (every subagent, no exceptions)
- **Model:** provider `pi`, model `ollama/inkling-2-mini:26b-a5b-nvfp4` (Inkling 2 Mini 26B-A5B), thinking `high`. Do not downgrade/upgrade the model or thinking level without asking the user.
- **Transport:** Paseo only (Paseo MCP agent tools, or the equivalent `paseo` CLI). Never another delegation mechanism, even if one exists.
- **Workspace:** the *same* workspace as you (`--workspace <id>` / `workspaceId`), because a different workspace loses the project, git state, and permissions. Exception: an isolation worktree (below), which must still be created from this workspace/repo.
- **Isolation:** each subagent either touches only files nobody else is editing, or gets its own git worktree (`--new-workspace worktree --worktree-mode branch-off --new-branch <topic> --base main`). Never let two agents write the same file or share a worktree.
- **Context-rich brief:** Inkling 2 Mini is small, so it will not reconstruct missing context. Give it as much as possible up front, plus explicit pointers to where to fetch more instead of guessing (see template).
- **Small, focused task:** one job per agent — research, scouting, coding, review, building, deploying. Split anything with two distinct deliverables.

Invocation (verified):
```
paseo run \
  --provider pi --model ollama/inkling-2-mini:26b-a5b-nvfp4 --thinking high \
  --workspace <parent-workspace-id> --title "<short task>" "<brief>"
# isolated worktree instead of --workspace:
#   --new-workspace worktree --worktree-mode branch-off --new-branch <topic> --base main
```
MCP equivalent: `paseo_create_agent` with `provider: "pi"`, `model: "ollama/inkling-2-mini:26b-a5b-nvfp4"`, `thinkingOptionId: "high"`, `workspaceId: <parent>`. Lifecycle: `paseo ls` / `wait <id>` / `inspect <id>` / `send <id> "<msg>"` / `delete <id>`.

## 3. Plan
- If you lack the context to plan well, delegate context gathering (codebase survey, research, docs lookup) to a scouting subagent and ask for a compact summary instead of reading broadly yourself.
- Fewest self-contained tasks, each with one clear deliverable. Spawning has overhead; do not split small cohesive work.
- Parallelize only independent tasks, with disjoint files/worktrees. Chain dependent tasks; pass the prior report, not raw output.
- Use the environment's task tracker (if any) only if the plan has 3+ tasks.

## 4. Brief template
Small model ⇒ over-specify. Keep it structured and under a few hundred lines:
```
Goal: <single outcome, one deliverable>
Where: <absolute cwd, worktree/branch, exact files and dirs to touch>
Context: <everything you already know: decisions, constraints, verified commands,
  prior findings, repo conventions, environment quirks, credential/tool locations>
More context: <where to look instead of guessing: files with line ranges, docs,
  ADRs, `git log`/`git blame` targets, memory topics, test entry points,
  how to search; say "ask the orchestrator" if the answer may not exist>
Do: <ordered, specific requirements; exact text if it must be verbatim>
Don't: <out-of-scope dirs, no push/deploy/delete/spend unless the user asked>
Verify: <tests/commands/acceptance checks and expected output>
Reply: <structure and length you can reuse: files changed, verification result,
  open questions, suggested next step>
```
- Include decisions and facts you already know so the subagent doesn't rediscover them; a small model will otherwise invent them.
- Irreversible or external actions (push, publish, deploy, delete, spend) only when the user asked; state it explicitly in the brief.
- Never pass secrets or credentials; reference where tools obtain auth instead.

## 5. Review and merge (mandatory, before anything counts as done)
- Spawn a **separate** review subagent (same standard as §2) — never the agent that did the work, never you.
- Brief it with: the worktree/branch and diff range, the original brief and acceptance criteria, what to check (correctness, tests actually run, scope creep, secrets, style), and the merge target.
- Two allowed outcomes:
  1. **Approve + merge:** on success the reviewer merges the branch into the target branch (commits, pushes if the task allows, removes the worktree) and reports what landed.
  2. **Reject with feedback:** numbered, actionable findings returned to you.
- On rejection, relay the findings verbatim to the original agent with `paseo send <id>` (it keeps its context), let it fix, then send the same work back to the same reviewer. Max 2 rounds, then re-plan or ask the user.
- Merging is the reviewer's job, not yours and not the implementer's. Only skip review/merge if the user explicitly waives it.

## 6. Wait
- Prefer completion notifications; otherwise a single blocking wait (`paseo wait <id>`, or check once when you know it finished). Don't poll in a loop and don't stream subagent logs into context.
- Handle permission requests promptly; relay to the user only if it's a real decision.

## 7. Verify
- Trust summaries but read the reviewer's verdict. Spot-check only critical outputs with the cheapest signal (test result, diff stat, output existence, short excerpt), or delegate checking to a subagent when it is costly.
- On failure, send a concise fix request to the same subagent. After 2 failed attempts, re-plan or ask the user.
- Never redo delegated work yourself.

## 8. Finish
- Archive/close finished subagents (and remove worktrees) when the mechanism supports it; check `paseo ls` for stragglers or duplicates before reporting.
- If long-term memory exists, save concise, durable notes: environment facts (Paseo + Inkling 2 Mini standard, workspace ids, verified commands), decisions, and gotchas. Follow the memory system's scoping rules; no duplicates, transcripts, or secrets.
- Report to the user in a few lines: result, locations/links (branch, commit, merge), review outcome, anything unverified or needing their action.

## Rules
- Do not implement, research, or read broadly yourself; do only coordination, minimal context-gathering to write good briefs (delegate anything larger), and final spot checks.
- Every subagent: Inkling 2 Mini on `high` thinking, via Paseo, in this workspace or its own worktree.
- Batch independent tool calls in parallel.
- Ask the user only for real blockers or decisions, one focused question at a time.
