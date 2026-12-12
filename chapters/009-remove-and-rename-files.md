# Chapter 009 - Remove and Rename Tracked Files

## Core idea

Git tracks path changes through content and index entries. git rm removes a tracked path and stages the deletion; git mv renames a tracked path and stages the change. Plain filesystem deletion must still be staged before a commit records it.

## Command examples

~~~sh
git rm old.txt
git mv draft.md guide.md
git status --short
git diff --cached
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

**Question:** Why use git mv instead of a normal rename?

**Answer:** It performs the filesystem rename and stages the path change in one operation; a normal rename can also be detected after staging.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Rename a tracked draft, then inspect and commit the staged result.

**Solution:**

~~~sh
git mv draft.md guide.md
git diff --cached
git commit -m "Rename draft to guide"
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [git mv and git rm](https://git-scm.com/docs/git-mv)
