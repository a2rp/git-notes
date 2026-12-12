# Chapter 017 - Merge Branches into a Shared Line

## Core idea

Merging combines histories. A fast-forward moves the current branch pointer when no divergent commit exists. A three-way merge creates a merge commit when both sides advanced. Review the target branch and working tree before merging.

## Command examples

~~~sh
git switch main
git merge feature/summary
git log --graph --oneline --all
git merge --no-ff feature/docs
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

**Question:** What does a fast-forward merge do?

**Answer:** It advances the current branch pointer to include commits already based directly on it; it creates no merge commit.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Merge a completed feature branch into main and inspect the resulting graph.

**Solution:**

~~~sh
git switch main
git merge --no-ff feature/summary
git log --graph --oneline --decorate -6
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [git merge](https://git-scm.com/docs/git-merge)
