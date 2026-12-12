# Chapter 013 - Compare Changes with Diff

## Core idea

Diff compares two states: working tree against index, index against HEAD, or two commits. A diff is a patch: plus lines are additions and minus lines are removals. Narrow comparisons by path when reviewing a large project.

## Command examples

~~~sh
git diff
git diff --cached
git diff HEAD
git diff main..feature/search
~~~

The exact output depends on repository state. Use **git status** to see the current state and **git diff** to inspect content changes before recording or discarding them.

## Worked explanation

Treat each command as an operation on a specific layer: working files, staging index, local history, or remote refs. The examples show how to inspect the current state, perform the requested action, and verify the outcome.

## Common mistakes

- Running the command from a different repository than intended.
- Confusing staged and unstaged changes.
- Skipping the inspection step before an operation that changes history or files.
- Reusing sample names without checking whether the path exists.

## Exercises - solved

**Question:** Which command reviews what is staged for the next commit?

**Answer:** git diff --cached compares the index with HEAD.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Make a staged and an unstaged edit, then review each separately.

**Solution:**

~~~sh
git diff -- notes.md
git diff --cached -- notes.md
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [git diff](https://git-scm.com/docs/git-diff)
