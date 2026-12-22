---
name: review-loop
description: Review, fix, then review again with fresh reviewers each round, aiming for the simplest solution that adds no tech debt.
argument-hint: "[PR number or base ref] [N rounds]"
disable-model-invocation: true
---

# Review loop

Each **round** is a cold review followed by a fix. Read [`review/SKILL.md`](../review/SKILL.md) first: the quoted section names below refer to it, and its Report section does not apply. Run **2 rounds**, or the number the user gives as `N rounds`. A bare number is a PR. You dispatch and judge; fresh sub-agents review and fix.

Spawn new reviewers every round, never a fork or a resumed one. Keep earlier findings, fixes, round numbers and the out-of-scope list out of their prompts.

## Setup

1. Follow "Resolve the inputs" once, and reuse the result every round.
2. Create a branch if you are on the default branch or a detached HEAD, then commit any uncommitted work that belongs to this change. Commits stay local. From here on the diff is `git diff <fixed-point> HEAD`, which leaves out unrelated edits.
3. List what is intentionally out of scope: anything the user, spec, ticket or ADRs exclude or defer.
4. Install dependencies if they are missing. Run the repo's typecheck, lint and tests, and record what already fails.

## Each round

### 1. Review

Follow "Spawn the reviewers in parallel". Skip Approach after round 1.

**If Approach recommends a different approach and it passes "Check each finding", stop before fixing anything.** Show the user the comparison table and your recommendation, and let them choose. If they switch, end the loop: the new approach needs implementing first. If they keep the current one, continue.

### 2. Judge

Follow "Check each finding", but give each finding one verdict instead of dropping any:

- **Fix**: it passes the check, and the fix needs no decision from the user.
- **Out of scope**: the problem existed before this change, or is on the out-of-scope list. Leave the code as it is, however easy the fix, and put it in the report.
- **Dismiss**: it fails the check for any other reason. Record the reason.
- **Ask**: the problem comes from this change, but the fix needs a product decision, contradicts the spec, or reaches well beyond the change. Hold it for the report.

Record every verdict for later rounds and the report. When a cold reviewer repeats a dismissed finding, reconsider it once on the new evidence. When a *fixed* problem comes back, the approach is wrong: move it to **Ask** with an alternative design instead of patching again.

Done when every finding has a verdict. **No Fix verdicts ends the loop.**

### 3. Fix

Give one fresh sub-agent all the Fix findings (problem, location, evidence), the directory, the spec path, the standards docs and the [design bar](../review/design.md). Its brief:

- **Validate each finding before you fix it.** Read the code and try to confirm the problem yourself. Decline it if the problem is not real, or if the best fix would leave the code worse. Judge only on evidence: how hard the fix is, who wrote the code and how confident the finding sounds do not count. Give the evidence for every finding you decline.
- Fix the root cause with the smallest change that meets the bar. Prefer deleting or reusing code to adding it. Suggested fixes from reviewers are optional.
- Change only what the findings need. Report any other bug you notice instead of fixing it.
- Preserve behaviour, except where the finding is a bug. Cover each bug with a test.
- Run the checks from Setup, then commit each fix separately, with only your own changes. The message describes the code change and does not mention the review.

Check the evidence for each declined finding. If it holds, the verdict becomes **Dismiss**, otherwise **Ask**.

Read the resulting diff yourself. If a fix is incomplete, a check newly fails, or the diff goes beyond the findings, send the fixer back once with the exact problem. If that does not settle it, `git revert` that fix and move its finding to **Ask**.

The round is done when every Fix finding is fixed or has a new verdict, and the checks show no new failures.

## Report

- Rounds run, the branch that holds the commits, and why the loop stopped: a clean review, only Ask findings left, a switch of approach, or the round limit. A review with open Ask findings is not clean. At the round limit, say that the last fixes were checked by tests but not by a cold review.
- **Fixed**: one line each, with the commit.
- **Dismissed**: one line each, with the reason.
- **Out of scope**: one line each, with the location, so the user can raise a ticket.
- **Ask**: each open decision, with your recommendation.
- Check results, including failures that existed before.
