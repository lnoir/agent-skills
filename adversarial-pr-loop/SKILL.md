---
name: adversarial-pr-loop
description: Implement tickets with subagents, then run fresh adversarial reviewers until a round comes back clean, then raise the PR. Supports an optional auto mode (--auto / "in auto mode") that opens a Draft PR before review, self-evaluates size/churn gates before escalating, and merges once clean and CI-green. Operator-invoked only — run this loop (and auto mode) only when explicitly asked (e.g. /adversarial-pr-loop, or "use the adversarial PR loop in auto mode"); never adopt either on your own judgement. Suited to sessions with no local worktree (where agent-pairing can't run), and to critical work generally — including as a review stage after an agent-pairing run.
---

# Adversarial PR loop

One orchestrator (you) drives each ticket through:

```
implement (subagent) → commit locally
  → adversarial review (fresh subagent)
  → orchestrator verifies findings
  → fix verified findings (back to implementer)
  → repeat review until a round has nothing worth fixing
  → push → PR
```

No PR is opened until a review round is clean. Do push the branch as a backup
after each implementer hand-back (a branch push, no PR): in a cloud container
local commits can vanish when the container is replaced. While no PR exists,
the backup branch is yours — amending a commit and force-pushing it is fine.
If the environment's permission rules block force-push (some permission modes
treat it as destructive), don't fight it: push a new commit instead. A plain
fast-forward push costs nothing more than an extra commit.

**Auto mode (`--auto` / "in auto mode"):** when the operator explicitly asks
for auto mode, read and follow [references/auto-mode.md](references/auto-mode.md).
It opens a Draft PR before the first review, self-evaluates the size and churn
gates before escalating, and merges automatically once clean and CI-green.
Never enable auto mode unless explicitly requested.

## 1. Plan the tickets

- Create a parent ticket and one child per piece of work, in whatever tracker
  this session has (`bst`, Linear, GitHub issues). If no tracker is reachable,
  keep the same structure in a `PLAN.md` at the repo root and say so in the PR.
- Put enough detail in each child that an agent can do it from the ticket
  alone: diagnosed breakages, file paths, a "Done when" section, and a rough
  **size estimate** (non-test lines). The estimate is what the size tripwire in
  §5 measures against, and the ticket text is what every reviewer gets (§3).
- Add blocking relations, and run in parallel only the tickets that are truly
  independent. Say which ones are sequential and why.
- A library bug found along the way gets its own ticket and its own loop in the
  library repo, with a minimal repro attached. Review the proposed fix
  adversarially *before* implementing it; for bug fixes, have the implementer
  work red/green (failing test first).

## 2. Launch implementers

One subagent per parallel ticket, on the strongest model available. The prompt
includes:

- Its own checkout and branch. For parallel agents, use a separate worktree per
  agent. If the repo uses relative path deps (sibling-repo references), make
  the worktree a **sibling** of the main checkout so the paths still resolve.
- Hard rules:
  - Commit locally only: no push, no PR, no `--no-verify`.
  - Use the repo's commit conventions and trailers.
  - Don't modify sibling repos.
- Process safety when agents share a machine:
  - Never kill processes by name (`pkill`/`killall`). Only kill PIDs you started.
  - Prefer OS-assigned ports over fixed ones.
- Environment gaps: install missing tools with the system package manager
  instead of writing stand-ins, and add them to the environment's setup script.
- If parallel branches need the same small fix, have both make it identically,
  as its own commit, so the merge is clean. Tell each agent to stay out of the
  other's files.
- The report must contain: the commits, per-suite test counts, judgement calls,
  and what was left undone.

## 3. Adversarial review

**Use a fresh reviewer every round.** Don't reuse the implementer or the
previous round's reviewer. Fixes introduce new bugs: in practice, a round-2 fix
has produced a round-3 blocker.

The reviewer prompt (template: [references/reviewer-prompt.md](references/reviewer-prompt.md)):

- It is read-only **with respect to the branch**: no edits, commits or pushes.
  Running things is expected — it may clone, install, and execute test suites
  in its own scratch area.
- It reviews exactly what the PR will contain (`git diff <base>...HEAD`). After
  a fix round, it focuses on the new commits, then skims the whole diff. For a
  **scoped review** (nit-only fixes, a trivial 1–2 line fix, a clean merge from
  base, a post-PR follow-up, or an auto-mode CI fix), it inspects only the
  fix/merge commit(s) and verifies each listed item is resolved without
  regression, rather than re-auditing the whole branch.
- **The brief:** the ticket's goal, "Done when" and size estimate, verbatim.
  Claims alone let a reviewer check the branch only against itself: round
  after round can harden a mechanism that defeats the ticket's purpose, and
  no one notices because every finding is internally consistent.
- **Claims to check:** what the branch says it does, so the reviewer verifies
  claims instead of trusting them (for a scoped review, limited to the
  fix/merge commit(s) or omitted if covered by items to verify).
- **Items to verify:** prior findings (or follow-up asks, merge conflicts, or CI
  failures for a scoped review), to confirm each is actually resolved without
  regressions.
- **An explicit out-of-scope list:** pre-existing issues already ticketed, and
  settled decisions. Without it, every round re-raises the same things.
- **Targeted hunts**, for example:
  - goal and proportion — does the branch still serve the brief, and is any
    mechanism out of proportion to the problem it solves? A finding here is
    as valid as a bug;
  - a fresh-clone run of install plus the full test suite — high value: the
    implementer's warm environment hides fresh-clone failures that hit CI on
    day one. Run it as a **different user from the implementer**, and as root
    if the implementer wasn't: containers and cloud sessions run as root, and
    permission-based fixtures (`chmod 000`) pass for one user and fail for
    the other;
  - process leaks and signal handling;
  - tests weakened to pass (compare against base) — a weakened assertion can
    hide a real bug in the code under test;
  - tests that don't test what they claim;
  - README vs actual behaviour;
  - DRY, YAGNI and file size against the repo's rules.
- **Output:** numbered findings, most severe first. Each one has a severity
  (blocking / should-fix / nit), a **likelihood** (common / plausible / rare),
  `file:line`, a concrete failure scenario, and **how it was verified** (read /
  ran / reproduced). Speculative findings are marked. A finding inside code a
  previous fix round added says so. If there is nothing worth fixing, the
  reviewer says "No findings" plainly and doesn't pad the list.

## 4. Triage (orchestrator)

- **Spot-check the key findings yourself** (grep or read the cited lines)
  before forwarding them. Don't forward unverified claims as orders.
- **Fix:** blocking items, should-fix items, and verified cheap nits introduced
  by the branch.
- **Prefer removal.** For a finding inside code this branch added, first ask
  whether deleting or narrowing that code, or documenting a limit, resolves
  it. A fix that brings in a new mechanism (a state machine, a retry counter,
  a scan with bounds) needs a stated reason, and it is the usual source of the
  next round's finding.
- **Weigh likelihood, not just severity.** A `rare` finding (it needs an
  unusual environment or a hand-made fault, such as an unwritable `refs/`) goes
  to the PR's known-limits list by default. Fix it only when the fix is cheap
  or the consequence is data loss or something outward-facing.
- **Don't fix in this PR**, and say why:
  - Speculative findings with no reproduction.
  - Pre-existing issues that need behaviour changes. Add them to the relevant
    follow-up ticket instead of widening the PR.
- Send the fix list back to the **same implementer** (it keeps its context),
  numbered, with the agreed resolution for each item where there was a design
  choice.
- **Scoped reviews** (used for nit-only rounds, trivial 1–2 line fixes the
  orchestrator makes directly, clean merges from base, post-PR follow-ups, and
  auto-mode CI fixes) still use a fresh reviewer, inspecting only the new
  commit(s):
  - If a review comes back with *only* nits worth fixing (no blocking or
    should-fix findings), fix them and run a scoped review of the fix
    commit(s) rather than another full round.
  - A clean scoped review satisfies the stop condition. Scoped reviews do not
    increment the full-round count; record them alongside full rounds in the PR
    body.
  - Re-enter the full review loop if the fix widens past the targeted files,
    the scoped review finds a blocking or should-fix issue, or a second
    consecutive scoped review still finds nits worth fixing (escalate if
    already at the round cap).
- **Prove a regression check catches the bug:** run it against the base commit
  before the fix (a temporary sibling worktree), not just against the fixed
  code. Record the failure rate if it's probabilistic.
- **Workarounds for upstream bugs:** cite the ticket in the code, and file a
  follow-up to remove the workaround, blocked by the fix.

## 5. Stop condition, merge and PR

- **Stop condition:** stop when a full round or a scoped review finds nothing
  worth fixing. Remaining items must be pre-existing, out of scope, or
  speculative, and must be ticketed, or rare and listed in the PR's known
  limits.
- **Round cap:** if round 5 is still producing verified findings worth fixing
  (other than a nit-only round resolved by a scoped review under §4), stop
  looping. Report the open findings and the round history to the operator and
  ask how to proceed — more rounds, descope, or ship with ticketed known
  issues. Expect most real bugs in rounds 1–2; rounds 3+ mostly catch
  regressions introduced by fixes, and small, clean tickets converge in two
  rounds.
- **Earlier stops: ask the operator before continuing when either fires**
  (in auto mode, self-evaluate first per
  [references/auto-mode.md](references/auto-mode.md)):
  - **Churn:** two full rounds in a row whose findings sit in code the previous
    fix round added. The loop is now hardening its own fixes; the usual way out
    is to remove that mechanism, not to patch it again.
  - **Size:** the branch's non-test diff passes 2× the ticket's size estimate
    (check this even when a round is clean, before opening or readying the PR).
    Report the estimate, the actual size and what grew, and let the operator
    choose between descoping and continuing.
- **Follow-up fixes after the loop** (the operator's or a PR reviewer's small
  asks once the PR is open) get a scoped review of the new commit, not a fresh
  loop — re-entering the full loop under the §4 scoped-review rule.
- **Fix your own commit message** if a reviewer shows it overclaims — amend and
  force-push the backup branch (not allowed once a PR is open), or, if
  force-push is blocked, note the correction in a follow-up commit message.
- **Merging another branch in.** If a sibling ticket merges first, merge
  `origin/<base>` into the branch with a merge commit, never a rebase.
  Regenerate lockfiles with tooling. Then run a scoped review of the merge
  commit (conflict resolutions, nothing lost from either side) — re-entering
  the full loop if conflict resolution is non-trivial or under the §4
  scoped-review rule.
- **The PR body** (template: [references/pr-body.md](references/pr-body.md))
  is short and holds what the diff can't show: ticket links, why and what
  changed, before/after test counts and how the new tests were shown to fail
  without the change, real-run results, what was not verified or still fails
  and why, the number of review rounds (and scoped reviews), and out-of-scope
  findings with the tickets they went to.
- **After the PR:**
  - Offer to subscribe to PR activity for CI and review comments.
  - When a PR merges, restart that branch from the latest base before any
    follow-up work.
  - **When the PR merges, close the loop in whatever tracker this session
    uses** before reporting done: finish the items this loop created or
    claimed, and record, per acceptance criterion, evidence a decision-maker
    can judge at a glance — the behaviour observed, the measured before/after,
    the test result, the real run. A link to the PR or commit is context,
    never the evidence. Follow the tracker's own guide for the rest of the
    lifecycle.

## Operational notes

- "Uncommitted/unpushed changes" stop hooks will fire repeatedly while agents
  work. Leave the hook alone; push only when the loop allows it.
