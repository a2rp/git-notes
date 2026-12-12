# Chapter 007 - Stage Selected Changes Carefully

## Core idea

The index is a snapshot of what the next commit will contain. Stage complete files with git add, or interactively choose hunks with git add -p. Review staged content separately from unstaged edits before committing.

## Command examples

~~~sh
git status --short
git add -p
git diff --cached
git restore --staged notes.md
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

**Question:** What is the purpose of the staging area?

**Answer:** It lets you select and review the exact content for the next commit independently from other working-tree edits.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Stage only one file from a repository with several modified files and inspect the staged patch.

**Solution:**

~~~sh
git add notes.md
git diff --cached -- notes.md
git status --short
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [Interactive staging](https://git-scm.com/book/en/v2/Git-Tools-Interactive-Staging)
