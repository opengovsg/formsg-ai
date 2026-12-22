---
name: make-pr
description: Write a PR body a human can understand at a glance and merge with confidence, using before/after visuals and captured evidence, then open or update the PR. Use when the user wants to open a PR, ship a finished branch, or write or rewrite a PR description.
---

# Make PR

The reader is a human reviewer deciding whether to merge. The body answers two questions: **what changed**, and **what proves it works**. Show both. Use prose only to introduce a visual or to state what a visual cannot.

## Workflow

### 1. Read the change

- Base: the ref the user gave, else the existing PR's base, else the repo's default branch.
- Read `git diff <base>...HEAD`, `git log <base>..HEAD`, the linked issue, and this conversation. If the branch has a PR, read its current body and keep evidence that still holds.
- List every **observable change**: a difference that a user, an API consumer, an operator or a calling module can see. For a refactor, the observable change is the code structure, and the claim to prove is that behaviour stays the same.
- Collect the terms that the code, UI and issue use for these things. The body uses those exact terms.

If the diff, commits, issue and conversation do not explain why the change exists, ask the user.

Done when every non-test file in the diff belongs to a listed change.

### 2. Capture the evidence

Match the effort to the risk:

| Situation | Evidence to capture |
| --- | --- |
| Small or low-risk change | One piece that proves the main claim |
| Risky change (permissions, data, payments, public API) | Base and head, plus the edge cases that could cause harm |
| Evidence already captured in this session or by the user | Reuse it if the code it covers has not changed since |
| The setup costs more than the proof is worth | Stop, state the gap, and tell the user what to capture |

Run independent captures at the same time, such as base and head. Pick the evidence for each change:

| Change | Evidence |
| --- | --- |
| UI | Screenshots of each state the change affects, including the edge cases (empty, error, loading, long content, mobile). Follow [SCREENSHOTS.md](SCREENSHOTS.md). |
| API, webhook, SDK, stored data | The real output for the same input on base and head, shown as a diff |
| Bug fix | The reproduction steps, with the result on base and on head |
| Performance | A table of base and head timings, with the command, sample size and environment |
| Logic or permissions | A table of inputs with the actual result on base and on head |
| Refactor | The same inputs on base and head, with identical output |
| Config, infra, migration | Output of the plan, dry run or migration, and the resulting state |

Typical edge cases are old data, missing optional values, flag off and failure paths. Passing unit tests and CI status already appear in the PR checks, so they are not evidence here. You may use the test runner to call the real code and record its output.

**Keep only good evidence.** Each piece must pass all three tests:

- **It proves the claim that matters.** Ask what the reviewer doubts most about this change, and prove that first. For a new prompt or generator, show what it produces, not that its setup commands run. Leave out proof of minor setup details.
- **It reads at a glance.** A reviewer sees the result within a few seconds, without knowing the tool that produced it. Turn raw logs and terminal output into the fact they prove: a before/after table, a trimmed diff, or a screenshot with the changed area in view.
- **It could have failed.** The evidence would look different if the change were broken. "The command ran without errors" rarely passes.

If a piece fails a test, capture something better. If you cannot, leave it out and state the gap: a clear gap is more useful to the reviewer than weak evidence.

Use test data only. PR bodies and screenshots may be public: no real user data, secrets or internal URLs.

Every result in the body comes from a run you did or one the user gave you. If something cannot be run, tell the user what is missing, and state the gap in the body.

**If a capture exposes a bug, tell the user before you write the body.** They decide whether to fix it now or ship with it. Put a bug that ships in the body, unless it is a security problem in a public repo: report that to the user only.

Done when each observable change has evidence that passes the three tests, or a stated gap.

### 3. Write the body

Follow [TEMPLATE.md](TEMPLATE.md) for the structure, the visuals and the writing rules. Use its structure even when the repo has its own PR template, but carry over any item that the repo's template marks as required.

### 4. Edit as the reviewer

If the `humanizer` skill is available, use its list of patterns to edit the prose. Where it conflicts with the writing rules in TEMPLATE.md, such as on voice and rhythm, TEMPLATE.md wins. Then read the draft as someone who has not seen the code, and fix it until each statement is true:

- Problem and the first visual are enough to say what changed.
- Every observable change appears in Before and after, and has evidence or a stated gap.
- Every term is one that the code, the UI, the issue or the team already uses.
- Every heading, table header and caption makes sense when read alone. If a reviewer could ask "what does this mean?", name the thing it refers to.
- Every paragraph that a diff, table, screenshot or diagram could replace has been replaced.
- Someone who reads only a piece of evidence and its heading can say what it proves. If they would ask "what is this supposed to show?", replace it or cut it.
- No fact or visual appears twice.

### 5. Draft inline comments

Write a comment only where a reviewer would stop and ask "why?". Use one or two sentences, for example: `note: optional for backwards compatibility, since prior snapshots don't have this.` Most PRs need zero to three.

### 6. Publish

Publish without a preview or a request for approval, unless the user asked for one. First check the commits to push, the body, the inline comments and the screenshots for real user data, secrets and internal URLs. Remove any that you find. Then:

1. Push the branch, and the screenshots if there are any.
2. Run `gh pr create --title <title> --body-file <file>`, or `gh pr edit <n> --body-file <file>` if the PR exists. Match the title style of the repo's recent PRs.
3. Post each inline comment with `gh api repos/{owner}/{repo}/pulls/{n}/comments`.
4. Open the PR page and check that the images and Mermaid diagrams render. If you cannot open it, ask the user to check.
5. Print the PR URL.
