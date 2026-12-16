---
name: fill-pr
description: Fill the pull request template of the current repo and propose a PR title, using the diff between the working branch and the branch it is based on. Use when asked to fill the PR template, write the PR description, or suggest a PR title.
argument-hint: "[base-branch]"
allowed-tools: Read, Glob, Bash(git log:*), Bash(git diff:*), Bash(git merge-base:*), Bash(git rev-list:*), Bash(git branch:*), Bash(git status:*), Bash(git symbolic-ref:*), Bash(git rev-parse:*), Bash(gh pr view:*)
---

# Fill PR template

Read-only: never create or edit the PR, commit, or push.

## 1. Find the template

Search the working directory, case-insensitive, in this order:

- `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE.md`
- `pull_request_template.md`, `docs/pull_request_template.md` (and uppercase variants)
- `.github/PULL_REQUEST_TEMPLATE/*.md`
- `.gitlab/merge_request_templates/*.md`

Several matches: ask which one to use. No match: stop and say so.

## 2. Resolve the base branch

First match wins:

1. The argument, if given (`$ARGUMENTS`).
2. `gh pr view --json baseRefName -q .baseRefName` if a PR already exists.
3. Among `origin/HEAD`, `origin/main`, `origin/master`, `origin/develop` and `origin/release/*` that exist, the one with the fewest commits in `git rev-list --count $(git merge-base <candidate> HEAD)..HEAD`. Ties go to the earlier candidate.

State the chosen base in the output.

## 3. Gather context

- `git log --format='%h %s%n%b' <base>..HEAD`
- `git diff --stat <base>...HEAD`
- `git diff <base>...HEAD` (three dots, so only this branch's own changes)
- `git status --short`: if there are uncommitted changes, warn that they are not covered.

## 4. Title

Follow the convention visible in `git log <base>` (conventional commits, ticket prefix such as `ABC-123` taken from the branch name, etc.). Imperative mood, at most ~72 characters, describes the outcome rather than the file list.

## 5. Fill the template

- Keep the template's structure, headings, and order.
- Fill each section from the diff and commits; be specific and brief.
- Tick a checkbox only when the diff proves it (for example tests added). Leave the rest unticked.
- If a field cannot be known from the diff (ticket links, screenshots, rollout plan), write `TODO:` rather than inventing it.
- Remove HTML comment instructions from sections you filled.

## 6. Output

1. Base branch used.
2. Proposed title.
3. The filled template in a single fenced `markdown` block, ready to paste.
