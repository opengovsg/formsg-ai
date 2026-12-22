# Screenshots

Capture UI evidence with the `agent-browser` CLI. Run `agent-browser skills get core` for its click, wait and selector syntax. If it is not installed, use another browser tool, or ask the user for the screenshots.

## 1. List the shots

List each page and state that the diff affects, with the steps to reach it. Read the changed components for their branches: empty, loading, error, disabled, flag off, permission denied, long content, mobile width. Include every state whose appearance or behaviour changed, and the nearby states a reviewer would worry about.

Use a short recording or numbered screenshots when the change is an interaction. Use Storybook if a state is hard to reach in the app, and say so in the caption. You may add a temporary story that sets the flags and data. Delete it after the capture.

## 2. Prepare

- Find how to start the app from the repo's docs or scripts. Ask the user only for what you cannot do, such as logging in.
- Use test accounts and test data.
- If dependencies are quick to install, check out the base in a second worktree (`git worktree add --detach <tmp>/base <merge-base>`) and run both versions at the same time on different ports. Remove the worktree afterwards.
- Otherwise, switch commits in place as described below. `git status --porcelain` must be empty first. If it is not, ask the user to commit or stash.

## 3. Capture

Save the images outside the repo, in a temporary directory. Use the same viewport, data and steps for before and after, so that the only difference is the change.

1. Record the current branch.
2. On the branch, capture `after-<page>-<state>.png` for every shot.
3. Open the base worktree's port, or run `git checkout --detach <merge-base>`. Wait for the dev server to reload, or restart it if dependencies or config differ.
4. Capture `before-<page>-<state>.png` for every shot that exists on the base.
5. If you switched commits, run `git checkout <branch>`, even if a capture failed.

Open every image. Check that it shows the intended state, that the difference is easy to see, and that it has no private data. If the full page hides the change, scroll to it and crop the image, with the same crop for before and after.

If the base cannot run, use the after images alone and give the reason in the PR body.

## 4. Publish

Do this in step 6 of [SKILL.md](SKILL.md), after the check for sensitive data. The images live on an orphan branch called `screenshots`, which is never merged. Use a worktree so that the feature branch stays clean.

```sh
git fetch origin screenshots   # fails if the branch does not exist yet
git worktree add -B screenshots <tmp>/screenshots origin/screenshots
# First time only, instead of the two lines above (git 2.42+):
# git worktree add --orphan -b screenshots <tmp>/screenshots

mkdir -p <tmp>/screenshots/.github/screenshots/<feature>
cp <captures>/*.png <tmp>/screenshots/.github/screenshots/<feature>/
git -C <tmp>/screenshots add .github/screenshots/<feature>
git -C <tmp>/screenshots commit -m "chore(screenshots): capture <feature>"
git -C <tmp>/screenshots push -u origin screenshots
git worktree remove <tmp>/screenshots
```

If a local `screenshots` branch has unpushed commits, push them first: `-B` resets it to the remote.

## 5. Embed

```md
<img src="https://github.com/<owner>/<repo>/blob/screenshots/.github/screenshots/<feature>/<file>.png?raw=true" width="400" alt="<what the image shows>">
```

Put before and after side by side in a table, with one row per state. Label each row with the state.
