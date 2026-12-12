# Chapter 012 - Read Commit History

## Core idea

Commit history is a directed graph of snapshots. A concise log is useful for orientation; formatted logs and graph views reveal branches, merges, authors, and dates. Use a commit ID to inspect a specific historical state.

## Command examples

~~~sh
git log --oneline -8
git log --graph --oneline --decorate --all
git show --stat HEAD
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

**Question:** What does --all add to a graph log?

**Answer:** It includes commits reachable from all local refs, not only the current branch.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Show a compact graph of all local branches and identify the current branch.

**Solution:**

~~~sh
git log --graph --oneline --decorate --all
git branch --show-current
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [git log](https://git-scm.com/docs/git-log)
