# Chapter 036 - Reverse a Commit with Revert

## Core idea

Revert creates a new commit that applies the inverse of an earlier commit. It is usually appropriate for published history because it preserves the existing commit graph. Reverting a merge commit requires choosing a mainline parent and affects future merges.

## Command examples

~~~sh
git log --oneline
git revert COMMIT_ID
git show --stat HEAD
git revert --abort
~~~

The exact output depends on repository state. Use **git status** to see the current state and **git diff** to inspect content changes before recording or discarding them.

## Worked explanation

Treat each command as an operation on a specific layer: working files, staging index, local history, or remote refs. The examples show how to inspect the current state, perform the requested action, and verify the outcome.

## Common mistakes

- Running the command from a different repository than intended.
- Confusing authentication with repository authorization.
- Skipping the inspection step before an operation that changes remote state.
- Reusing sample branch or path names without checking the actual project.

## Exercises - solved

**Question:** Why is revert usually safer than reset for a published change?

**Answer:** It adds a new inverse commit without moving shared branch history backward.

**Check:** Confirm the current branch, staging state, and recent history with **git status -sb** and **git log --oneline**.

## Terminal coding challenge - solved

**Task:** Create a new commit that reverses a selected published commit and inspect the result.

**Solution:**

~~~sh
git revert COMMIT_ID
git show --stat HEAD
git log --oneline -4
~~~

**Verification:** Inspect the resulting files, branch, or commit. For history changes, verify the new graph and ensure shared history was not rewritten unexpectedly.

## Remember

Review the effect before committing or undoing work. Prefer a new corrective commit when others may already depend on the published history.

## References

- [git revert](https://git-scm.com/docs/git-revert)
