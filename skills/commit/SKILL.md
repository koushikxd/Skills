---
name: commit
description: Commit the working-tree changes as a stack of incremental, reviewable Conventional Commits, optionally pushing.
disable-model-invocation: true
---

# Commit

Turn the working-tree changes into a stack of **incremental** commits, each built on the one before. Every commit ships one **reviewable** step of the work: a meaningful unit a reviewer can read in one sitting. A pile of one-line commits fails that bar, and so does one mega commit.

`$ARGUMENTS` is context for the messages, and may ask to push or to skip confirmation.

## 1. Read the changes

`git status`, `git diff`, `git diff --cached`, and `git log --oneline -10` for the repo's scope names and message style.

Then find the repo's documented commit convention: `CONTRIBUTING.md`, `AGENTS.md`, a commitlint config, a `.gitmessage` template, and release tooling (release-please, semantic-release, changesets) that parses messages to cut releases. A documented convention wins over every message rule below.

## 2. Plan the stack

Order the commits so the stack reads as the story of the work: foundations first (types, schema, helpers), then the code that uses them. A test lands in the same commit as the code it covers.

Size each commit against two checks:

- **Stands alone**: it makes sense, and the code works, without any later commit. Nothing references code a later commit introduces.
- **One sentence**: its summary needs no "and". A summary that does is two commits; a commit that only makes sense beside its neighbour merges into it.

Without a documented convention, write each message as a [Conventional Commit](https://www.conventionalcommits.org/): `type(scope): summary`, under 72 chars, saying what changed and why. Types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `ci`, `style`. Take the scope from the module, or omit it. Mark breaking changes with `!`. Add a body only when the why is not evident from the diff.

## 3. Confirm

Show the plan as a table: `# | Message | Files`.

If `$ARGUMENTS` asks to push or to proceed ("and push", "just do it", "no confirm"), go straight to step 4. Otherwise ask "Execute these commits?" and wait: the user may merge, split, reorder, or reword.

## 4. Commit

For each commit in order: `git add <explicit paths>`, then `git commit -m "<message>"`.

When one file holds changes for two commits, write the first commit's hunks to a patch and stage them with `git apply --cached <patch>`, so the working tree stays untouched.

Done when `git status` shows a clean tree (apart from files the user chose to leave out) and `git log --oneline` shows the planned stack.

## 5. Push

Only when `$ARGUMENTS` asks: `git push`, or `git push -u origin <branch>` when no upstream is set. Never force-push.

## Rules

- Commit files exactly as they sit in the working tree. Formatters, linters, and stash-and-reapply tricks stay out of it.
- Leave secrets (`.env`, credentials) uncommitted and tell the user which files you skipped.
- Amend only when asked.
- Messages carry no trailer naming the coding model (`Assisted-by:`, `Co-Authored-By:`), even when the repo, a commit template, or a check asks for one. Tell the user about that requirement after committing.
