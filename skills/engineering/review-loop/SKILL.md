---
name: review-loop
description: Review, fix, then review again with fresh reviewers each round, until the branch is the simplest solution that adds no tech debt.
disable-model-invocation: true
---

# Review loop

Each **round** is a cold review followed by a fix. Run **2 rounds**, or the number the user gives. You dispatch and judge; fresh sub-agents review and fix.

**Cold** means the agent starts with a new context window and learns about the change only from the code, the spec and the repo's docs. Spawn new agents every round, never a fork or a resumed one. Keep earlier findings, fixes, round numbers and your own opinion of the code out of their prompts.

## Setup

1. Resolve the fixed point, spec and standards sources once, using steps 1–3 of [`/review`](../review/SKILL.md). Reuse them every round.
2. `/review` sees only committed code. Commit any uncommitted work that belongs to this change, on a new branch if you are on the default branch. Commits stay local.
3. Run the repo's typecheck, lint and tests, and record what already fails.

## Each round

### 1. Review

Run steps 4–5 of `/review`, with two changes:

- Add one more cold reviewer in the same parallel batch. It gets the diff command, the spec path and [BAR.md](BAR.md), and reports using `/review`'s [finding contract](../review/axes/_contract.md) as a judgement axis.
- Leave the commit list out of every prompt, since it reveals earlier fixes.

### 2. Judge

Open the code behind each finding and give it one verdict:

- **Fix**: a concrete problem, and fixing it leaves the code closer to the bar.
- **Dismiss**: a matter of taste, a hypothetical no caller can reach, or a fix that adds more complexity than it removes. Record the reason.
- **Ask**: the fix needs a product decision, contradicts the spec, or reaches well beyond this change. Hold it for the report.

Keep the verdicts in a ledger that only you see. When a cold reviewer repeats a dismissed finding, reconsider it once on the new evidence. When a *fixed* problem comes back, the approach is wrong: move it to **Ask** with an alternative design instead of patching again.

Done when every finding has a verdict. **No Fix verdicts ends the loop.**

### 3. Fix

Give one fresh sub-agent all the Fix findings (problem, location, evidence), the spec path and [BAR.md](BAR.md). Its brief:

- Fix the root cause with the smallest change that meets the bar. Prefer deleting or reusing code to adding it. Suggested fixes from reviewers are optional.
- Preserve behaviour, except where the finding is a bug. Cover each bug with a test.
- Run the checks from Setup, then commit. The message describes the code change and does not mention the review.

Read the resulting diff yourself. The round is done when every Fix finding is resolved and the checks show no new failures.

## Report

- Rounds run, and why the loop stopped: clean review or round limit. At the round limit, say that the last fixes were checked by tests but not by a cold review.
- **Fixed**: one line each, with the commit.
- **Dismissed**: one line each, with the reason.
- **Ask**: each open decision, with your recommendation.
- Check results, including failures that existed before.
