---
name: review-loop
description: Review, fix, then review again with fresh reviewers each round, aiming for the simplest solution that adds no tech debt.
argument-hint: "[PR number or base ref] [N rounds]"
disable-model-invocation: true
---

# Review loop

Each **round** is a cold review followed by a fix. Read [`review/SKILL.md`](../review/SKILL.md) first: the quoted sections below are in it. Its Report section does not apply. Run **2 rounds**, or the number the user gives as `N rounds`. A bare number is a PR. You dispatch and judge; fresh sub-agents review and fix.

Spawn new reviewers every round, never a fork or a resumed one. Keep earlier findings, fixes, round numbers and the out-of-scope list out of their prompts.

## Setup

1. Follow "Resolve the inputs" once, and reuse the result every round.
2. Create a branch if you are on the default branch or a detached HEAD, then commit any uncommitted work that belongs to this change. Commits stay local. From here on the diff is `git diff <fixed-point> HEAD`, which leaves out unrelated edits.
3. List what is intentionally out of scope: anything the user, spec, ticket or ADRs exclude or defer.
4. Install dependencies if they are missing. Run the repo's typecheck, lint and tests, and record what already fails.

## Each round

### 1. Review

Follow "Spawn the reviewers in parallel". Skip Approach after round 1.

### 2. Judge

Follow "Check each finding", but give each finding one verdict instead of dropping any:

- **Fix**: it passes the check, and neither Out of scope nor Ask applies.
- **Out of scope**: the problem existed before this change, or is on the out-of-scope list. Leave the code as it is, however easy the fix.
- **Dismiss**: it fails the check for any other reason.
- **Ask**: the problem comes from this change, but the fix needs a product decision, contradicts the spec, or reaches well beyond the change. Hold it for the report.

When a reviewer repeats a dismissed finding, reconsider it once on the new evidence. When a *fixed* problem comes back, the approach is wrong: move it to **Ask** with an alternative design instead of patching again.

Done when every finding has a verdict and a reason. Then take the first case that applies:

- **Approach recommends a design that the Fix findings would not lead to anyway**: stop and report, with the comparison table and your recommendation, so the user can choose. If they keep the current design, continue from here with the same verdicts. If they switch, the loop ends, because the new design needs implementing first.
- **No Fix verdicts**: end the loop.
- **Otherwise**: go to Fix.

### 3. Fix

Give one new sub-agent [fixer.md](fixer.md), the [design bar](../review/design.md), the Fix findings (problem, location, evidence), the directory, the spec, the standards docs, and the checks with their existing failures.

When it returns:

- **Declined finding**: check the evidence. If it holds, the verdict becomes Dismiss, otherwise Ask.
- **Diff**: read it yourself. If a fix is incomplete, a check newly fails, or the diff goes beyond the findings, send the fixer back once with the exact problem. If that does not settle it, `git revert` that fix and move its finding to Ask.

Done when every Fix finding is fixed or has a new verdict, and the checks show no new failures.

## Report

- Rounds run, the branch that holds the commits, and why the loop stopped: a clean review, only Ask findings left, a design choice for the user, or the round limit. A review with open Ask findings is not clean. At the round limit, say that the last fixes were checked by tests but not by a cold review.
- **Fixed**: one line each, with the commit.
- **Dismissed**: one line each, with the reason.
- **Out of scope**: one line each, with the location, so the user can raise a ticket.
- **Ask**: each open decision, with your recommendation.
- Check results, including failures that existed before.
