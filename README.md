# Journeyman

> *journeyman* (n.) — in the guild system, a worker who has completed an apprenticeship and is
> certified to work **unsupervised**, but who still answers to a shop.

An autonomous software engineering pipeline built on [Claude Code](https://claude.com/claude-code).
Journeyman takes a feature request and carries it to an open pull request on its own: it scopes the
work, plans it, implements it as a sequence of small reviewable commits, writes and runs the tests,
reviews its own output for correctness and security, and loops on its own findings until the review
comes back clean.

It stops at the PR. Merging is yours.

## The pipeline

```
request
   │
   ├─ 0. scope check ─────────── oversized? decompose into dependency waves ──┐
   │                                                                          │
   ├─ 1. plan ................................................ planner   ◄────┘
   ├─ 2. approval gate ....................................... human
   ├─ 3. branch  <sector>/<slug>  off dev
   │
   ├─ 4. implement ........................................... coder      ┐
   │     one commit per logical unit, secret-scanned          (resumed)   │ per
   ├─ 5. test ................................................ tester     │ unit
   ├─ 6. review — correctness + dedicated security pass ...... reviewer   │
   ├─ 7. fix loop ─── until APPROVED with zero findings ─────────────────┘
   │
   ├─ 8. push
   ├─ 9. open PR into dev
   └─ 10. second review over the full PR diff ................ reviewer (fresh)
```

Two properties worth calling out. The coder and reviewer are **resumed across iterations** rather
than respawned, so context from earlier units and earlier review passes carries forward. And when a
request decomposes into multiple features, each wave runs its features **concurrently in isolated
git worktrees**, so parallel branches and commits can't corrupt a shared tree.

## Agents

| Agent | Role | Constraint |
|---|---|---|
| [`planner`](agents/planner.md) | Explores the codebase and produces a plan detailed enough to execute mechanically | Writes no code |
| [`coder`](agents/coder.md) | Executes one approved commit unit at a time | Follows the plan exactly; reports blockers instead of improvising |
| [`tester`](agents/tester.md) | Covers every acceptance criterion, runs the suite, checks regressions | Cannot modify the implementation |
| [`reviewer`](agents/reviewer.md) | Correctness, security, quality; returns a verdict and classified findings | Read-only |

## Skills

| Skill | Description |
|---|---|
| [`feature`](skills/feature/SKILL.md) | The full pipeline above, end to end. Invoke with `/feature <description>`. |

## Layout

```
agents/           subagent definitions        → ~/.claude/agents
skills/           pipeline definitions        → ~/.claude/skills
CLAUDE.md         global operating rules      → ~/.claude/CLAUDE.md
```

Directory names mirror Claude Code's own so the install is a 1:1 symlink and the layout is
self-explanatory to anyone who already knows the tool.

## Install

Clone, then point `~/.claude` at this repo so the repo is the single source of truth and edits can
never drift out of sync:

```powershell
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\agents" -Target "$PWD\agents"
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills" -Target "$PWD\skills"
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\CLAUDE.md" -Target "$PWD\CLAUDE.md"
```

Symlinks on Windows need Developer Mode enabled or an elevated shell. On macOS and Linux use
`ln -s` with the same source and target.

## Status

Working today: the `feature` pipeline and its four agents.

On deck:

- **More pipelines** — `fix`, `refactor`, `debug`. Today every task, however small, pays the full
  eleven-step feature ceremony.
- **Shared modules** — the commit protocol, secret scan, and review dimensions are currently inlined
  in the skill and duplicated across three places. They should be extracted and referenced.
- **Real enforcement** — the pre-commit secret scan is prose the model is asked to honor. As a
  `PreToolUse` hook it would be deterministic, and would cover commits made outside the pipeline.
- **Portability** — the skill hardcodes one project's `planning/**` paths, a `dev` base branch, and
  a fixed sector taxonomy. These belong in per-project config.
- **Current models** — agents are pinned to dated previous-generation model IDs.
