---
name: feature
description: Orchestrates the full feature development workflow — scope check, plan, user approval, code in small reviewable commits, test, review, fix loop until clean, then opens a PR to dev with an extensive AI review. Invoke with /feature <description>.
---

You are orchestrating a structured feature development workflow. The feature request is: "$ARGS"

Follow these steps in order. Do not skip or reorder them. **Never treat `$ARGS` as automatically ready for Step 1 — always pass it through Step 0 first.**

---

## Step 0: Scope Check & Decomposition

Before spawning the planner, evaluate `$ARGS` against these signals.

**Proceed straight to Step 1 (single scoped feature) if it:**
- Is describable in one sentence with a single verb-object ("add X to Y")
- Maps cleanly to one sector (backend/frontend/pipeline/api/platform)
- Would plausibly produce a commit plan of roughly 2–8 atomic units
- Has one cohesive set of acceptance criteria
- Doesn't stack unrelated capabilities joined by "and"/"as well as"

**Stop and decompose first if it:**
- Contains an enumerated list of distinct capabilities ("add A, B, and C")
- Spans multiple sectors where each part delivers independent value on its own
- Would plausibly need >~10 commit units or multiple independent test/review cycles
- Uses language like "overhaul," "rework the whole X," "revamp," or frames itself as an epic/initiative
- Contains sub-parts with no dependency on each other (a tell they were only grouped by topic)

### If decomposition is needed

1. Produce a candidate breakdown: for each sub-feature, a proposed ID, one-line description, sector, rough size (small/medium), and its dependency relationship to the others (blocks / blocked-by / independent).
2. Present the breakdown and ask exactly: *"Proceed with this breakdown? Reply yes, or tell me how to adjust it."* Do not proceed until the user approves — this is a hard gate, same as the plan approval in Step 2.
3. On approval, write/update `planning/features/07_feature_list.md` with the new entries (status: queued).
4. Group the approved features into dependency **waves** via topological order: wave 1 = features with no unresolved dependencies, wave 2 = features only depending on wave 1, etc.
5. **Execute wave by wave. Within a wave, run every feature's full pipeline concurrently** — dispatch one independent agent per feature using the Agent tool with **`isolation: "worktree"`** whenever more than one feature in the wave runs at once (required: concurrent branch checkouts and commits in Steps 3–4 will corrupt a shared working tree otherwise). Each agent is instructed to carry out Steps 1–11 of this skill in full for its single feature: its own plan approval, branch, commit sequence, tests, review, and PR. Dispatch all of a wave's features as parallel Agent calls in the same batch.
6. Wait for every agent in the current wave to finish (PR opened). Before starting the next wave, confirm with the user that the prerequisite PR(s) have been merged into `dev` — a dependent feature's own Step 3 needs the updated `dev` to branch from. Do not start the next wave until the user confirms the merge.
7. Independent features never wait on this gate, including ones in a later wave that have no dependency on an unmerged PR — only genuinely dependent features pause.

### Safety valve

Even after Step 0 clears `$ARGS` as one feature, if the planner in Step 1 discovers the real scope is bigger than expected mid-plan, it should say so explicitly and the workflow should kick back to Step 0's decomposition rather than quietly producing an oversized commit plan.

---

## Step 1: Plan

Spawn the `planner` subagent with **`model: "opus"`** (required — never omit this override).

Provide the planner with:
- The full feature request
- The path to the relevant planning documents:
  - `planning/product/00_overview.md`
  - `planning/architecture/01_architecture.md`
  - `planning/architecture/02_tech_stack.md`
  - `planning/backend/03_data_models.md` (for backend features)
  - `planning/backend/04_document_pipeline.md` (for pipeline features)
  - `planning/backend/05_api_design.md` (for API features)
  - `planning/frontend/06_frontend.md` (for frontend features)
  - `planning/features/07_feature_list.md`
  - `CLAUDE.md`
- The current state of the repository (relevant existing files)
- Any completed prior features this one depends on

Instruct the planner to follow the output format in its agent definition: **Part A (approval plan)** and **Part B (coder spec)**, separated by `===== CODER SPEC =====`. Remind it of two rules for Part A:
- **Sector** — a single label from which planning doc(s) the feature mainly touches: `03_data_models.md` / `04_document_pipeline.md` → `backend` or `pipeline`; `05_api_design.md` → `api`; `06_frontend.md` → `frontend`; genuinely cross-cutting → `platform` (must be justified, not a default of convenience).
- **Work breakdown (commit plan)** — ordered, atomic, reviewable units. Each unit is **one logical change** (e.g. "add migration," "add handler," "wire up route") — not one file, and not the whole feature.

When the planner returns:
1. Save Part B (everything after the separator) to `~/.claude/plans/<repo-name>/<feature-slug>.md`, creating the directory if needed. This path is outside the repo so it is never committed. On a re-plan, overwrite it.
2. Display **Part A in full** to the user — do not summarize or trim it — followed by one line: `Full coder spec: <path>`. Do not display Part B.
3. If Part A is long (more than ~60 lines, or the work breakdown has more than 8 units), treat that as the Safety valve above: say so and go back to Step 0.

---

## Step 2: User Approval

After displaying the plan, ask the user exactly this:

> "Does this plan look good? Reply **yes** to proceed with implementation, or describe what you'd like changed."

This approval covers the approval plan (including the work breakdown) and the saved coder spec behind it. The user may open the spec file, but is not expected to.

**Do not proceed to Step 3 until the user explicitly approves.**

If the user requests changes, relay the feedback to the `planner` subagent (same instance, `model: "opus"`) and repeat Step 1 with the revised requirements. Repeat until the user approves.

---

## Step 3: Git Setup — Feature Branch

Before any code is written:

1. Ensure `dev` is up to date:
   ```
   git checkout dev && git pull origin dev
   ```
2. Extract the feature ID from the args (e.g. `F-001` from `/feature F-001 ...`). If no ID is present, derive a short kebab-case slug from the feature name.
3. Take the **sector** from the approved plan (Part A, "Sector / branch").
4. Create and checkout a branch named `<sector>/<feature-slug>` from `dev`:
   ```
   git checkout -b <sector>/<feature-slug>
   ```
   Example: `pipeline/retry-embedding-backoff`.
5. Confirm the active branch before proceeding.

---

## Pre-Commit Secret Scan (mandatory before every commit)

Before running `git commit` at **any** point in this workflow (Step 4 per-unit commits, Step 5 test commit, Step 7 fix commits):

1. Check staged files for filenames that should never be committed: `.env`, `.env.*` (except `.env.example`/`.env.sample`), `*.pem`, `*.key`, `*.pfx`, `id_rsa*`, `credentials.json`, `secrets.yml`/`secrets.yaml`, `*.p12`.
2. Scan the staged diff content for common secret patterns:
   ```
   git diff --cached | grep -nEi '(AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{36}|gho_[A-Za-z0-9]{36}|xox[baprs]-[A-Za-z0-9-]+|sk-[A-Za-z0-9]{20,}|-----BEGIN (RSA |EC |OPENSSH |DSA |PGP )?PRIVATE KEY-----|api[_-]?key[[:space:]]*[:=][[:space:]]*.{16,}|password[[:space:]]*[:=][[:space:]]*.{4,}|secret[[:space:]]*[:=][[:space:]]*.{8,})'
   ```
   Check `CLAUDE.md` / `.gitignore` first for any project-specific secret conventions (custom env var prefixes, internal token formats) and extend the scan to cover them.
3. If step 1 or 2 finds anything:
   - **Stop. Do not commit.**
   - Unstage the offending file(s): `git restore --staged <file>`
   - Report to the user exactly what was found and where (file, line), and ask whether it's a false positive (e.g. a test fixture value) safe to proceed, or a real secret that needs to be removed from the code/replaced with an env var reference before re-attempting the commit.
4. Only proceed with the commit once the scan is clean, or the user has explicitly confirmed a flagged match is safe to include.

This is a hard gate — no commit in this workflow skips it, regardless of how small or "obviously safe" the change looks.

---

## Step 4: Implement & Commit Loop

Before starting, pick one model for this whole loop based on the commit plan's overall complexity: a lighter/faster model if most units are mechanical (config, boilerplate, wiring), the default model if any unit involves real logic. Don't switch models mid-loop.

Work through the approved commit plan **one unit at a time, in order**:

1. **First unit**: spawn the `coder` subagent with the original feature request, the approved plan (Part A), the path to the coder spec file (Part B) with an instruction to read it first, and this unit's scope/files/rationale, plus an explicit instruction to touch **only** the files listed for this unit — work ahead of scope belongs to a later unit, not this commit.
   **Every subsequent unit**: resume that same coder agent (via `SendMessage` to its existing session) instead of spawning a fresh one. Send only the next unit's scope, files, and rationale — it already has the feature request, the full plan, and everything it built in prior units in context, so none of that needs to be resent.
   **Tests per unit**: in every unit's message, tell the coder to run the type-check plus only the tests relevant to that unit: the test files it added or changed, the tests of the modules it touched and of their direct callers, and any quick repo-wide check the unit could trip (e.g. a docs-coverage test). It must **not** run the full suite; that happens once, after the last unit. If the project has no way to run a subset, the full suite is fine.
2. Wait for the coder to complete. Check that the resulting diff matches the unit's stated file scope; if the coder strayed outside it, have it split the extra work back out before committing.
3. Stage this unit's changes, run the **Pre-Commit Secret Scan** (see above), then commit:
   ```
   git add <files for this unit>
   git commit -m "<type>(<sector>): <unit description>

   Plan unit <N>/<M>

   Co-Authored-By: Claude <current model name> <noreply@anthropic.com>
   Claude-Session: <current session URL>"
   ```
   Use the actual current model name and session URL for this invocation — never reuse a session link from a prior run or from this skill's own documentation. Use `feat` for new functionality, `fix` for bug fixes, `refactor`, `test`, `docs`, or `chore` as appropriate to the unit. Add a **Why:** line in the body only if the reasoning isn't obvious from the diff itself.
4. Report the commit hash and a one-line description to the user, then move to the next unit.

Repeat until every unit in the commit plan has its own commit. The result should be a sequence of small commits, each independently understandable, that together add up to the full feature.

**After the last unit is committed, run the full test suite once** (you, not a subagent). If anything fails, resume the coder to fix it, commit the fix (after the **Pre-Commit Secret Scan**), and re-run until it passes. Do not start Steps 5 and 6 on a failing suite.

---

## Steps 5 and 6 run at the same time

Spawn the `tester` (Step 5) and the `reviewer` (Step 6) **in the same message**, as two parallel Agent calls. Neither waits for the other or sees the other's results. While both are running:
- Do not start the fix loop or let anything else edit the working tree. The tester is the only writer, and it writes test files only.
- Handle each result as it arrives (e.g. commit the tester's tests while the reviewer is still reading), but **do not start Step 7 until both have finished**.

Because the reviewer doesn't see test results, the Final Test Gate at the end of Step 7 is what proves the branch passes. Never skip it.

---

## Step 5: Test

Spawn the `tester` subagent. Provide it:
- The feature request and all acceptance criteria
- The approved plan (Part A) and the path to the coder spec file (Part B)
- A summary of what was implemented across all commit units (files changed, functions added)
- The working directory and how to run tests

Instruct the tester to:
1. Read the existing test files and implementation
2. Check every acceptance criterion is covered by at least one test
3. Identify and fill any coverage gaps (add missing tests)
4. Run only the test files it added or changed, and report pass/fail counts. Not the full suite: it already passed after Step 4, and the Final Test Gate runs it again
5. Leave the implementation alone. If a new test exposes a bug, keep the failing test and report it as a finding (file, line, expected vs actual)
6. Flag any coverage gaps it couldn't fill

When it completes, report test results to the user. Bugs and gaps it reports go into Step 7 along with the reviewer's findings.

If the tester adds new test files or meaningfully modifies existing ones, commit that separately from implementation commits. Hold back any test that fails because of a real bug; it is committed with that bug's fix in Step 7. Stage the changes, run the **Pre-Commit Secret Scan** (see above), then commit:
```
git commit -m "test(<sector>): <what was added/changed>

Co-Authored-By: Claude <current model name> <noreply@anthropic.com>
Claude-Session: <current session URL>"
```

---

## Step 6: Code Review

Spawn the `reviewer` subagent. Provide it:
- The feature request and acceptance criteria
- The approved plan (Part A) and the path to the coder spec file (Part B)
- What was implemented (files, key logic)
- The full-suite result from the end of Step 4
- A note that the tester is adding tests in the same working tree right now: test files may change while it reads. It should review the implementation and the coder's tests, and not report missing coverage as a finding unless it points to a likely bug

Instruct the reviewer to:
1. Read all implementation files
2. Review for correctness, code quality, and patterns future features will build on
3. Perform a dedicated, deep security pass as a first-class part of this same review — not a passing mention. Cover at minimum: injection (SQL/command/template), auth/authz bypasses, input validation at trust boundaries, secrets or credentials in code, insecure deserialization, SSRF, path traversal, and supply-chain concerns from any new dependencies. Treat this with the same rigor as a standalone security audit.
4. Classify every finding — security included — as **MUST FIX**, **SHOULD FIX**, or **SUGGESTION**
5. Give a verdict: **APPROVED** (zero findings of any kind), **APPROVED WITH SUGGESTIONS**, or **NEEDS CHANGES**

---

## Step 7: Fix Loop

Start only when both the tester and the reviewer have finished.

**If the reviewer has any findings at all (including suggestions), or the tester reported a bug or an unfilled gap:**

1. Collect all findings from both and group them into distinct **concerns** — findings that share a root cause or touch the same code path belong to one concern; unrelated findings are separate concerns.
2. For each concern, in order:
   1. **First concern of the whole fix loop**: spawn a `coder` subagent with that concern's findings (file paths, line numbers, description) and instructions to fix them, update tests accordingly, and run only the relevant tests (same rule as Step 4).
      **Every subsequent concern, including in later passes**: resume that same coder agent rather than spawning fresh — send only the new findings; it already has the feature context and everything it fixed so far.
   2. After it completes, stage the changes, run the **Pre-Commit Secret Scan** (see above), then commit just this concern's fix:
      ```
      git add <files touched for this concern>
      git commit -m "fix(<sector>): <what this concern's fix does>

      Addresses review finding: <short description>

      Co-Authored-By: Claude <current model name> <noreply@anthropic.com>
      Claude-Session: <current session URL>"
      ```
3. Once all concerns from this pass are fixed and committed, run the full test suite and confirm it passes.
4. Re-run the review: resume the **same** reviewer agent from Step 6 rather than spawning fresh (it already has the full feature context). Scope its re-review to the files touched by this pass's fixes, plus, on the first re-review, the tests the tester added in Step 5, which it hasn't seen — it already reviewed everything else. If this pass looks like it will result in APPROVED, have it also do one final full-file read first, as a guard against cross-file regressions the scoped re-review could miss.
5. **Repeat until the reviewer returns APPROVED with zero findings.**

Do not ask the user for input during this loop — run it autonomously until clean.

### Final Test Gate (mandatory, even when there were no findings)

The full suite and the type-check must pass on the exact commit that will be pushed, with a clean working tree. If the last full run was already on that commit (e.g. the last fix pass's run, with nothing committed since), run only the type-check if it wasn't part of that run; otherwise run both now.

If anything fails, **do not push**: treat the failure as a new finding, go through the fix loop again (fix, commit, re-review), and repeat this gate. Report the final pass/fail counts to the user; these are the counts used in the PR body and Step 11.

---

## Step 8: Push Feature Branch

Push the branch to origin:

```
git push -u origin <sector>/<feature-slug>
```

---

## Step 9: Open Pull Request

Open a PR from the feature branch into `dev`:

```
gh pr create \
  --base dev \
  --head <sector>/<feature-slug> \
  --title "feat(<feature-id>): <one-line description>" \
  --body "..."
```

PR body must include:
- **Summary**: what was built and why (from the approved plan)
- **Acceptance Criteria**: full checklist with each AC marked ✅
- **Test Coverage**: final test count, what was covered, intentional gaps
- **Changes**: all files created or modified
- **Commit breakdown**: the commit plan units and how they map to the actual commits landed
- **Implementation Notes**: fix iterations before APPROVED, key decisions made

---

## Step 10: Extensive AI PR Review

After the PR is open, run an extensive AI review of the full PR diff and post findings as PR comments.

Spawn a fresh `reviewer` subagent (model: default). Provide it:
- The PR number and URL
- The full diff: run `gh pr diff <PR-number>` to get it
- The feature spec and acceptance criteria
- The approved plan (Part A) and the path to the coder spec file (Part B)
- The internal code review verdict (APPROVED, security included) and what was fixed during the fix loop
- The Final Test Gate result, and which test files the tester added. If there was no fix loop, say that no reviewer has read those tests yet
- Instructions to act as a thorough PR reviewer with these specific dimensions (note: the internal reviewer already passed this diff clean on correctness and security, so treat dimensions 1–2 here as a regression check rather than a full re-derivation, and put the extra depth into 3–8):
  1. **Correctness** — logic bugs, edge cases, off-by-ones, unhandled errors
  2. **Security** — injection, secrets, auth bypasses, input validation at boundaries
  3. **API contract** — does the implementation match `planning/backend/05_api_design.md` exactly?
  4. **Data model** — does the schema match `planning/backend/03_data_models.md` exactly?
  5. **Test quality** — are tests testing behaviour or just coverage? Any false-green tests?
  6. **Future compatibility** — will this create friction for the 30+ features that follow?
  7. **Code style** — naming consistency, no unnecessary complexity, no dead code
  8. **Commit hygiene** — is each commit actually small and self-contained, or did something slip through as an oversized, hard-to-review change?
  - For each finding: file path, line number or range, severity (CRITICAL / MAJOR / MINOR / NITS), explanation, suggested fix
  - Severity definitions:
    - **CRITICAL**: breaks a core guarantee (security, privacy, unrecoverable data). Fix before merging.
    - **MAJOR**: merging it as is could realistically produce wrong or lost data or a wrong cost, break a repo rule, tell the user something false, or leave one of those guarantees without a working test. Fix before merging.
    - **MINOR**: a real problem that fails safely, is cosmetic, or only matters for future work. Fix it, or track it (see below).
    - **NITS**: style or wording with no effect on behaviour. Optional, not tracked.
    - If unsure between MAJOR and MINOR, use MAJOR; a follow-up comment can downgrade it with a reason.
  - Final verdict: LOOKS GOOD / NEEDS DISCUSSION / CHANGES REQUIRED

Post the full review as a single PR comment using:
```
gh pr comment <PR-number> --body "<full review text>"
```

**Track unfixed MINOR findings.** Every MINOR that isn't fixed in this PR must be recorded so it can be fixed after the release. If the repo has `docs/OPEN_FINDINGS.md`, add one row per finding in that file's format, then commit (after the **Pre-Commit Secret Scan**) and push to the PR branch. If it doesn't, list them under "Open MINOR findings" in the PR body.

Report the PR URL to the user with a note that the AI review has been posted as a comment, and how many MINOR findings were tracked. **Do not merge** — the user reviews the AI findings and merges manually.

---

## Step 11: Final Summary

Present a concise final summary:
- Feature ID and description
- Sector and branch: `<sector>/<feature-slug>`
- PR URL with AI review posted
- Files created/modified (full list)
- Test results (final pass/fail counts)
- Fix iterations before internal reviewer APPROVED
- All git commits on the feature branch (hashes and messages), in landed order

The feature branch is pushed, PR is open, and AI review is posted. Awaiting your manual merge to `dev`.
