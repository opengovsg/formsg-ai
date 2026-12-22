---
name: review
description: Review changes with independent reviewers for Correctness (does it do what was asked, without bugs or security holes?), Design (is it simple, consistent and free of tech debt?) and Approach (is there a better way to solve the problem?), then check each finding before reporting it. Use when the user wants to review a branch, a PR or work in progress, or asks to "review since X".
---

# Review

Independent reviewers read the change **cold**: each starts with a new context window and knows only the code, the spec and the repo's docs. You resolve the inputs, then check what they find.

## 1. Resolve the inputs

- **Code**: the working tree. If the PR is not checked out, create a worktree outside the repo and do everything from there: `git fetch origin pull/<n>/head && git worktree add --detach <dir> FETCH_HEAD`.
- **Fixed point**: the commit the change started from, `git merge-base <base> HEAD`. `<base>` is the ref the user named, exactly as given. Otherwise take the PR's base branch (`gh pr view <n> --json baseRefName -q .baseRefName`), else the repo's default branch, then run `git fetch origin <branch>` and use `origin/<branch>`, because the local branch may be stale.
- **Diff**: `git diff <fixed-point>`, plus untracked files that belong to the change. Stop if the diff is empty.
- **Spec**: the ticket named in the commits or PR, a path the user gave, or a matching file in `docs/`, `specs/` or `.scratch/`. If there is none, continue and say so in the report.
- **Standards**: the repo's docs on how code is written, such as `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `CONTEXT.md` and `docs/adr/`.

## 2. Spawn the reviewers in parallel

Use one new `general-purpose` agent for each brief. Give it the directory, the diff command, any untracked files, and the paths below. Keep your own opinion of the code out of the prompt.

- **Correctness**: [correctness.md](correctness.md) and the spec
- **Design**: [design.md](design.md) and the standards docs
- **Approach**: [approach.md](approach.md), the fixed point, the spec and the standards docs. With no spec, give it one sentence on the problem that does not mention the solution. Run it when the change makes a design choice, such as a new module, stored state, data shape, API or flow.

Ask Correctness and Design for each finding as: `file:line`, the quoted code, the problem and its concrete cost, the evidence, and a suggested fix. No findings is a valid result.

For a change that is only comments, formatting or docs for people, run Correctness alone. Skills, `CLAUDE.md` and other agent instructions are behaviour, so review them like code.

## 3. Check each finding

Open the cited code yourself. Keep a finding only when the problem is real, this change caused it, and fixing it is worth the cost at this scope. Drop:

- code or rules that do not say what the finding claims
- problems that existed before the change. A regression in an untouched caller, a missing requirement and a missing test all come from the change, so keep those.
- anything a linter, formatter or typechecker catches
- hypotheticals that no caller can reach, and matters of taste

Merge findings that share a cause.

For Approach, confirm that the recommended option would work in this repo and that the problem it avoids is real.

## 4. Report

List the findings under `## Correctness` and `## Design`, worst first. Under `## Approach`, give the comparison table and the recommendation. End with one line: the count for each, the worst problem, and how many you dropped.

Post to the PR only if the user asks, following [COMMENTS.md](COMMENTS.md). When you are done, remove any worktree you created.
