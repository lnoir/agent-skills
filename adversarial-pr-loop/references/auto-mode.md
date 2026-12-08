# Auto mode

Active **only** when the operator explicitly invokes it (e.g.
`/adversarial-pr-loop --auto`, or "use the adversarial PR loop in auto mode").
Never enable auto mode on your own judgement.

Everything in [../SKILL.md](../SKILL.md) still applies — fresh reviewer every
round, orchestrator verification before fixes, no `--no-verify`, process
safety — except for the overrides below.

## Lifecycle

```
implement (subagent) → commit locally → push → open Draft PR
  → adversarial review (fresh subagent)
  → orchestrator verifies findings
  → fix verified findings (back to implementer) → push new commits
  → repeat review until clean (nit-only round → scoped review of fixes)
  → check size gate → update PR body → mark PR ready → wait for CI → merge
```

- **Open a Draft PR before the first review.** Once the implementer hands back
  work ready for review, push the branch and open a Draft PR using
  [pr-body.md](pr-body.md) (with initial details and the Review section marked
  in progress), then launch the first adversarial reviewer.
- **No force-push.** Because a PR exists from round 1 onward, push new commits
  for every fix round — never amend or force-push. Record commit-message
  corrections in a follow-up commit message.
- **When a full round or scoped review is clean:**
  1. **Check the size gate.** If the branch's non-test diff exceeds 2× the
     estimate — or exceeds a previously justified baseline by more than +50% of
     the original estimate — evaluate or escalate per "Self-evaluating
     early-stop gates" before readying the PR.
  2. **Update the PR body** with the final `What changed`, `Size` (actual vs
     estimate), `Checked`, `Not verified`, `Review` (full rounds + scoped
     reviews, plus any self-resolved gates and their rationale), and any
     `Known limits` and ticketed `Out of scope` items, within the length
     [pr-body.md](pr-body.md) gives.
  3. **Mark the Draft PR ready for review** (`gh pr ready`).
  4. **Wait for CI (if configured).** First confirm whether the repo configures
     PR CI (e.g. `.github/workflows/`, other CI config, or check runs on recent
     PRs/commits). When CI is configured, wait briefly after pushing or calling
     `gh pr ready` for check runs to register before polling status so you do
     not merge ahead of webhook startup. If CI fails on a real bug in this
     branch:
     - Fix it and run a scoped review of the fix commit. If the fix triggers
       full-loop re-entry under `SKILL.md` §4, convert the PR back to Draft
       (`gh pr ready --undo` if supported) and re-enter the full loop —
       counting new full rounds against the 5-round cap (escalate if already at
       round 5).
     - Once clean, return to step 1 (skipping step 3 if the PR remained ready).
     - Escalate after 2 failed CI-fix attempts on the same PR.
  5. **Merge the PR** using the repo's standard merge method:
     - If merge fails solely because the branch is behind `origin/<base>`,
       follow §5: merge `origin/<base>` with a merge commit and run a scoped
       review of the merge. If the merge triggers full-loop re-entry under
       `SKILL.md` §4, follow the same revert-to-Draft, round-cap, and
       return-to-step-1 path as step 4; otherwise refresh the PR body if
       needed, wait for CI, and retry merge. Escalate on non-trivial conflicts
       or repeated failure.
     - Never bypass branch protection or required human approvals. If policy or
       required approvals block merging, leave the PR ready, report why, offer
       to subscribe (`SKILL.md` §5), and stop. (Do not offer to subscribe once
       a PR is merged.)
  6. **Continue unblocked work.** If dependent tickets are now unblocked, start
     them from the updated base (or merge `origin/<base>` into parallel sibling
     branches per §5).

## Self-evaluating early-stop gates

When the **size** or **churn** gate from §5 fires (including the size gate on a
clean round), inspect the code yourself before escalating to the operator:

- **Size (> 2× estimated non-test lines):** read the diff against the ticket
  brief.
  - If the growth is **justified** (the estimate missed necessary plumbing,
    real requirements, or fixes for verified bugs without scope creep), record
    why and note the justified actual size as the new baseline in the PR body's
    `Size:` line, then continue. If subsequent rounds grow materially further
    (more than +50% of the original estimate past that baseline) without
    cutting, escalate.
  - If the growth is **not justified** and you know what to trim (bloated
    mechanism, unrelated refactor, speculative hardening), tell the implementer
    specifically what to cut, simplify, or split to a follow-up ticket, and
    continue the loop.
  - **Escalate** if the scope call is genuinely ambiguous or if a cut round
    still leaves the diff oversized without clear justification.
- **Churn (two consecutive full rounds with findings in code the previous fix
  round added):** read the churning code and both rounds' findings.
  - If the mechanism is **justified** and the new finding is a narrow,
    contained bug rather than structural thrashing, give the implementer the
    exact fix and continue — at most once per mechanism. If a third consecutive
    round still finds defects in the same mechanism, escalate.
  - If the mechanism is **not justified** (the loop is hardening its own
    fix-round machinery), instruct the implementer to remove or narrow it — or
    replace it with a documented known limit per §4 — and continue the loop.
  - **Escalate** if you cannot tell whether the mechanism is needed, or if
    churn persists after simplifying.

Record every self-resolved gate (which gate fired, justified vs redirected,
and why) in the PR body's `Review` section so the operator has an audit trail
after merge.

## Always escalate

When escalating mid-loop — or post-ready on an unresolved branch, CI-fix, or
merge failure — **leave or convert the PR back to Draft** (`gh pr ready --undo`
if supported) and update its `Review` section with the open findings, round
history, and any self-resolved gates before reporting to the operator. For
external blocks after `gh pr ready` (policy, approvals, or out-of-scope CI
failures), leave the PR ready and offer to subscribe.

Auto mode never self-waives:

- **Round cap:** if round 5 is still producing verified findings worth fixing
  (other than a nit-only round resolved by a scoped review under §4), stop and
  escalate with the open findings, round history, and any earlier gates you
  self-resolved.
- **Unresolved gates or retry caps:** ambiguous or unresolved size/churn gates,
  further growth past a justified size baseline, a third consecutive churn
  round on the same mechanism, a second consecutive scoped review still finding
  nits when already at the round cap, or 2 failed CI-fix attempts.
- **External blocks:** required human review/approvals, branch protection
  rejecting merge (other than being behind base), missing credentials, unclear
  ticket requirements, or CI failures outside this branch's scope (e.g.
  unrelated flaky infrastructure).
