---
name: commit
description: Create clean, logically-scoped git commits — split mixed working trees into focused commits (down to individual hunks) and match the repo's commit message convention (ticket-prefixed format by default, terse `scope: description` in ~/dotfiles)
triggers:
  - commit and push
  - cmp
  - commit one logical chunk, keep it as small as possible
  - commit a chunk of unstaged changes
  - split unstaged changes into commits
  - commit and push in dotfiles repo
---

# Commit

Use this skill whenever the user asks you to create a git commit for the current work.

## Workflow

1. Review the current git state before committing:
   - `git status`
   - `git diff` (and `git diff --cached` if anything is already staged)
   - `cat` untracked files — don't skip them; new config directories or files are often part of the change
   - `git log -10 --oneline` to detect the message convention (see [Commit message format](#commit-message-format))
2. If any files are already staged, commit only them.
3. Otherwise group changes by *feature intent*, not by file:
   - A single feature can span multiple files (e.g. adding a tool touches `brew.sh`, a window-manager config, and a new `<tool>/.config/...` dir together).
   - A single file can contain **multiple unrelated hunks** — don't assume file-level granularity is enough (e.g. an unrelated `brew install <tool>` line next to the real feature line).
   - A bug fix, a refactor, and an unrelated cleanup are separate commits even if touched in the same session.
   - Leave out unrelated untracked files, generated files, likely-local artifacts, and scaffolding/placeholder files (e.g. scripts still full of `<name>` template blocks).
4. Decide scope:
   - Default: split all relevant changes into the smallest set of logically consistent commits and commit them one by one.
   - If the user asks for "one logical chunk": pick the most complete, self-contained group and commit only that. Do not ask the user to choose between chunks.
5. Stage only the current group:
   - Whole files that are 100% part of the group: `git add <file>`.
   - Never use `git add -A` / `git add .` on a mixed working tree.
   - A file that mixes concerns: interactive `git add -p` is not scriptable here. Run `git diff -U0 <file>` to see exact line numbers, hand-build a minimal patch with just the wanted hunk, and apply it to the index:
     ```
     git apply --cached - <<'EOF'
     diff --git a/<file> b/<file>
     index <old>..<new> <mode>
     --- a/<file>
     +++ b/<file>
     @@ -<a>,<b> +<c>,<d> @@ <context>
      ...
     EOF
     ```
     Keep the hunk header's line counts accurate (`@@ -a,b +c,d @@`) or `git apply` will fail to match context.
6. Verify before committing: `git diff --cached` must show *only* the intended group; `git status` must show the unrelated edits still unstaged.
7. Commit with a message matching the repo convention. DO NOT add a `Co-Authored-By:` line.
8. Run `git status --short` after committing and confirm the result.
9. If more changes remain for another logical commit (and the scope from step 4 calls for it), repeat from step 3.

## Important

- Push behavior:
  - In `~/dotfiles`: `git push` by default, unless the user asked not to push.
  - Everywhere else: do not push unless the user explicitly asks (e.g. "commit and push", `cmp`).
- Keep commits focused — prefer more small commits over one large one.
- If there are no relevant changes, do not create an empty commit.
- If hooks fail, fix the issue and create a new commit. Never bypass hooks.
- When pushing several commits, push one at a time rather than a single `git push`: push the oldest unpushed commit first (`git push origin <commit-sha>:<branch>`), confirm its pre-push hook output, then push the next one. This isolates a hook failure to the single commit that caused it.
- `git push` can re-run a pre-push hook (tests, type-check) whose combined output exceeds the tool's inline limit and gets truncated to a saved file. Don't judge push success/failure from the truncated preview — read or tail the saved output file to confirm the hook actually passed before reporting the push as done.

## Commit message format

Always check `git log -10 --oneline` first — the repo's real history wins over the defaults below.

### `~/dotfiles` (and repos with the same terse style)

`<scope>: <short lowercase description>` — one line, present-tense imperative, no ticket prefix, no body. Examples from history: `ghostty: add terminal support`, `brew: install dropbox`, `git: update mergetool conf`, `wezterm: notifications`. Bare single-word subjects like `editor` or `gitignore` also appear when the area is self-explanatory — match whichever pattern the most recent commits use.

### Default (work repos)

We have a handful of simple standards for commit messages which help us to generate readable changelogs. Please follow this wherever possible and mention the associated issue number.

- **1st line:** Max 80 character summary
   - If you see a similar prefix in the last commit messages, e.g. MYZ-123456, use this prefix in the summary. If there is no prefix in previous commits, check the branch name for a similar prefix with a task number.
   - Written in past tense e.g. "Fixed the thing" not "Fixes the thing"
   - Start with one of: Fixed, Changed, Updated, Improved, Added, Removed, Reverted, Moved, Released, Bumped, Cleaned
- **2nd line:** [Always blank]
- **3rd line:** `ref <issue link>`, `fixes <issue link>`, `closes <issue link>` or blank
- **4th line:** Why this change was made - the code includes the what, the commit message should describe the context of why - why this, why now, why not something else?

#### Example

```
MYZ-123456 Added config flag for disabling page analytics

- analytics are brand new under development, therefore they need to be behind a flag
- not using the developerExperiments flag as that is already in wide use and we aren't ready to deploy this anywhere yet
- using the term `pageAnalytics` as this was discussed as best reflecting what this does
```

## Success criteria

- `git diff --cached` before each commit contains exactly one feature's worth of changes across however many files it touches.
- Unrelated unstaged/untracked changes are untouched after the commit.
- The commit subject matches the convention seen in `git log --oneline`.
