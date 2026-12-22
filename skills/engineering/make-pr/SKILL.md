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

Run the feature and capture what it does, on the base and on the head. Pick the evidence for each change:

| Change | Evidence |
| --- | --- |
| UI | Screenshots of each state the change affects, including the edge cases (empty, error, loading, long content, mobile). Follow [SCREENSHOTS.md](SCREENSHOTS.md). |
| API, webhook, SDK, stored data | The real output for the same input on base and head, shown as a diff |
| Bug fix | The reproduction steps, with the result on base and on head |
| Performance | A table of base and head timings, with the command, sample size and environment |
| Logic or permissions | A table of inputs with the actual result on base and on head |
| Refactor | The same inputs on base and head, with identical output |
| Config, infra, migration | Output of the plan, dry run or migration, and the resulting state |

Cover the edge cases a reviewer would ask about: old data, missing optional values, flag off, failure paths. Unit tests and CI status already appear in the PR checks, so they are not evidence here.

**Keep only good evidence.** Each piece must pass all three tests:

- **It proves the claim that matters.** Ask what the reviewer doubts most about this change, and prove that first. For a new prompt or generator, show what it produces, not that its setup commands run. Leave out proof of minor setup details.
- **It reads at a glance.** A reviewer sees the result within a few seconds, without knowing the tool that produced it. Turn raw logs and terminal output into the fact they prove: a before/after table, a trimmed diff, or a screenshot with the changed area in view.
- **It could have failed.** The evidence would look different if the change were broken. "The command ran without errors" rarely passes.

If a piece fails a test, capture something better. If you cannot, leave it out and state the gap: a clear gap is more useful to the reviewer than weak evidence.

Use test data only. PR bodies and screenshots may be public: no real user data, secrets or internal URLs.

Every result in the body comes from a run you did or one the user gave you. If something cannot be run, tell the user what is missing, and state the gap in the body.

Done when each observable change has evidence that passes the three tests, or a stated gap.

### 3. Write the body

Follow [TEMPLATE.md](TEMPLATE.md) for the structure, the visuals and the writing rules. Use its structure even when the repo has its own PR template, but carry over any item that the repo's template marks as required.

### 4. Edit as the reviewer

Run the `humanizer` skill on the prose if it is available. Then read the draft as someone who has not seen the code, and fix it until each statement is true:

- Problem and the first visual are enough to say what changed.
- Every observable change appears in Before and after, and has evidence.
- Every term is one that the code, the UI, the issue or the team already uses.
- Every heading, table header and caption makes sense when read alone. If a reviewer could ask "what does this mean?", name the thing it refers to.
- Every paragraph that a diff, table, screenshot or diagram could replace has been replaced.
- Someone who reads only a piece of evidence and its heading can say what it proves. If they would ask "what is this supposed to show?", replace it or cut it.
- No fact or visual appears twice.

### 5. Draft inline comments

Write a comment only where a reviewer would stop and ask "why?". Use one or two sentences, for example: `note: optional for backwards compatibility, since prior snapshots don't have this.` Most PRs need zero to three.

### 6. Preview, then publish

Show the title, the full body, the inline comments, any local screenshot paths, and what will be pushed. Wait for approval. Then:

1. Push the branch, and the screenshots if there are any.
2. Run `gh pr create --title <title> --body-file <file>`, or `gh pr edit <n> --body-file <file>` if the PR exists. Match the title style of the repo's recent PRs.
3. Post each inline comment with `gh api repos/{owner}/{repo}/pulls/{n}/comments`.
4. Open the PR page and check that the images and Mermaid diagrams render. If you cannot open it, ask the user to check.
5. Print the PR URL.
