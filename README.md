# Journeyman

**An autonomous software engineer that never merges its own code.**

> *journeyman* (n.) — in the guild system, a worker who has completed an apprenticeship and is
> certified to work **unsupervised**, but who still answers to a shop.

Journeyman takes a feature request and carries it all the way to an open pull request: it scopes the
work, plans it, implements it as a sequence of small reviewable commits, writes and runs the tests,
reviews its own output for correctness and security, and loops on its own findings until the review
comes back clean.

Then it stops and hands you the diff.

Built on [Claude Code](https://claude.com/claude-code).

---

## Autonomy you can actually audit

Most agent pipelines ask you to trust a black box: a request goes in, a large opaque diff comes out.
Journeyman is built the other way around. Its autonomy is deliberately **bounded between two
approval gates**, and everything it does inside those bounds leaves a trail you can read.

**You approve the plan before a single line is written. You approve the merge after every line is
reviewed.** In between, it works without interrupting you — and produces a commit history designed
to be read by a human who wasn't watching.

### Where it stops and waits for you

| Gate | What you're asked | Why it stops |
|---|---|---|
| **Scope** | *"Proceed with this breakdown?"* | Oversized requests get decomposed into dependency-ordered features first — no silent 40-file mega-diffs |
| **Plan** | *"Does this plan look good?"* | A short approval plan — what and why, the commit breakdown, how each acceptance criterion is tested, what needs your sign-off, decisions and risks — shown in full and never summarized, with a link to the full coder spec behind it |
| **Secrets** | *"Is this a real secret or a fixture?"* | Any credential pattern in a staged diff halts the commit and unstages the file |
| **Dependencies** | *"Has the prerequisite PR merged?"* | Dependent work won't branch from a stale base |
| **Merge** | Nothing — it's yours | Journeyman opens the PR and stops. It has never merged anything. |

The plan gate is a genuine loop, not a formality: reject it and the planner revises and re-presents,
as many times as it takes. Nothing proceeds until you say yes.

### Where it runs on its own

Once you've approved the plan, the implement → test → review → fix cycle runs to completion without
pestering you. The fix loop is explicitly autonomous — it repeats until the reviewer returns
**APPROVED with zero findings**, not merely "good enough." You get one interruption, not thirty.

---

## Separation of powers

No single agent can both write code and bless it. The roles are split, and the split is enforced by
the tools each agent is given — not merely by asking it nicely.

| Agent | Role | Constraint | Enforced by |
|---|---|---|---|
| [`planner`](agents/planner.md) | Explores the codebase, produces a plan detailed enough to execute mechanically | Cannot write code | **Tooling** — no `Edit` or `Write` |
| [`coder`](agents/coder.md) | Executes one approved commit unit at a time | Cannot approve its own work; reports blockers instead of improvising | Tooling + instruction |
| [`tester`](agents/tester.md) | Covers every acceptance criterion, runs the tests it adds, reports bugs | Must not touch the implementation | Instruction |
| [`reviewer`](agents/reviewer.md) | Correctness, security, quality; returns a verdict and classified findings | **Cannot modify anything it reviews** | **Tooling** — read-only: no `Edit`, `Write`, or `Bash` |

That last row is the one that matters most. A reviewer that can edit code can quietly fix what it
finds and report clean. Journeyman's reviewer is structurally incapable of it — every finding must
travel back through the coder and land as its own visible commit.

**Reviewed twice, by design.** The internal reviewer works from the plan and the implementation. A
second, *fresh* reviewer then reads the full PR diff with no memory of building it — checking API
contracts, data models, test quality, forward compatibility, and commit hygiene, and posting its
findings publicly on the PR.

---

## The pipeline

```
request
   │
   ├─ 0. scope check ──── oversized? decompose into waves ──┐
   │        ▲ HUMAN GATE                                    │
   ├─ 1. plan ..................................... planner ◄┘
   ├─ 2. approval  ▲ HUMAN GATE — loops until you say yes
   ├─ 3. branch  <sector>/<slug>  off dev
   │
   ├─ 4. implement ................................ coder     ┐
   │      one commit per logical unit            (resumed)    │ per
   │      relevant tests per unit, then full suite            ┘ unit
   ├─ 5. test ..................................... tester    ┐ at the
   ├─ 6. review — correctness + security pass ..... reviewer  ┘ same time
   ├─ 7. fix loop ── until APPROVED, zero findings
   │      final test gate: full suite must pass before push
   │
   ├─ 8. push
   ├─ 9. open PR into dev
   ├─ 10. independent review of the full diff ..... reviewer (fresh)
   │
   └─ ✋ STOPS.  The merge is yours.
```

---

## Built for the reviewer, not the demo

**Small commits, always.** The plan is decomposed into atomic units — "add migration," "add
handler," "wire up route" — and each becomes its own commit. One logical change each: not one per
file, and never one giant "implement feature" blob. If the coder strays outside a unit's declared
file scope, the extra work is split back out before the commit lands.

**Every commit traces to an approved decision.** Commits carry their plan unit (`Plan unit 3/7`),
the model that wrote them, and a session link. You can follow any line of code back to the plan you
approved and the conversation that produced it.

**Review findings become visible commits.** Each fix is committed separately, tagged with the
finding it addresses. The fix history is part of the record, not squashed away.

**PRs explain themselves.** Every PR body ships the acceptance-criteria checklist, final test
counts with intentional gaps called out, the full file list, how commits map to plan units, and how
many fix iterations it took to reach a clean review.

**Security is a first-class pass, not a footnote.** The reviewer runs a dedicated audit — injection,
auth bypasses, boundary validation, secrets in code, deserialization, SSRF, path traversal, and
supply-chain risk from new dependencies — with findings classified MUST FIX / SHOULD FIX /
SUGGESTION.

**Secrets are scanned before every commit.** Filename patterns and staged-diff content are both
checked. On a hit the pipeline stops, unstages, and asks — it never decides for itself that
something is safe.

**Parallel work can't corrupt your tree.** When a large request decomposes into several features,
each wave runs concurrently in **isolated git worktrees**, so simultaneous branches and commits stay
independent.

**Context carries forward.** The coder and reviewer are *resumed* across iterations rather than
respawned — later units and re-reviews retain everything learned earlier, instead of re-deriving it
from scratch.

---

## Layout

```
agents/           subagent definitions        → ~/.claude/agents
skills/           pipeline definitions        → ~/.claude/skills
CLAUDE.md         global operating rules      → ~/.claude/CLAUDE.md
```

Directory names mirror Claude Code's own, so installation is a 1:1 symlink and the layout is
self-explanatory to anyone who already knows the tool.

## Install

Clone, then point `~/.claude` at this repo so the repo is the single source of truth and the two can
never drift apart:

```powershell
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\agents" -Target "$PWD\agents"
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills" -Target "$PWD\skills"
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\CLAUDE.md" -Target "$PWD\CLAUDE.md"
```

Windows symlinks require Developer Mode or an elevated shell. On macOS and Linux, `ln -s` with the
same source and target.

Then invoke it:

```
/feature F-001 add retry with exponential backoff to the embedding pipeline
```

## Status

Working today: the `feature` pipeline and its four agents.

Known gaps, stated plainly — a pipeline that argues for auditability should be auditable itself:

- **The secret scan is a pipeline step, not a hook.** It runs as a mandatory instruction the model
  follows, not as tooling that makes skipping impossible. Moving it to a `PreToolUse` hook would
  make it deterministic and extend it to commits made outside the pipeline.
- **One pipeline for every job.** A one-line bug fix currently pays the full eleven-step ceremony.
  `fix`, `refactor`, and `debug` pipelines are on deck.
- **Shared logic is duplicated.** The commit protocol, secret scan, and review dimensions are
  inlined in the skill and restated in up to three places. They should be extracted and referenced.
- **Project layout is hardcoded.** The skill assumes one project's `planning/**` paths, a `dev` base
  branch, and a fixed sector taxonomy. These belong in per-project config.
- **Models are pinned to dated IDs.** The agents reference previous-generation model versions.
