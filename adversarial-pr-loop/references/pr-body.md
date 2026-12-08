# PR body template

The body is for someone deciding whether to trust the merge, with the diff
open beside it. Write what the diff can't show:

- why the change exists and the judgement calls in it;
- how the new tests were shown to fail without the change;
- what was **not** verified (a platform, a live system, a path CI doesn't run);
- the review trail.

Leave out what the diff already shows: no file-by-file list, no restating of
commit messages or test names.

Length: readable in about a minute. For a small PR that is 150–250 words;
longer only when a gate fired, a limit was accepted or something is
unverified. Drop a heading that has nothing under it (no "None"). One line
where one line does.

```markdown
## Tickets
{parent and child ticket links, on one line when there are few}

## What changed
{2–4 sentences: why, the shape of the change, judgement calls and why}

Size: {estimate} non-test lines estimated, {actual} actual{; if over 2×: what
grew and the decision to continue (operator or auto-mode rationale)}.

## Checked
- {suite}: {n passed} on base, {n passed} here {a table only for 3+ suites}
- {what the new tests cover, in a line; how they were shown to fail without
  the change: base commit or mutation, with the failure rate if probabilistic}
- {what was run for real, end to end, and the result}

## Not verified
- {what wasn't run or couldn't be, and what would check it}
- {scenarios that still fail, and why}

## Review
{N} adversarial rounds{ + M scoped reviews}; {final round clean / stopped at
round cap per operator decision}. {In auto mode, until the loop ends: "in
progress".}
{Only if it happened: an early stop (churn, size, round cap) and its
resolution (operator decision or auto-mode rationale).}

{Only if any:}
Known limits (rare findings documented instead of fixed):
- {limit}: {why it is rare}

Out of scope (ticketed, not fixed here):
- {finding} → {ticket link}
```
