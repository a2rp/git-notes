# Chapter 032 - Use a Graphical Git Client

## Core idea

A graphical client presents changed files, staged hunks, history, branches, and merge tools visually. It does not change Git fundamentals: review which files are staged, inspect diffs, write clear messages, and confirm the active branch before committing.

## Command examples

~~~sh
git status --short
git diff
git diff --cached
git log --graph --oneline --all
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

**Question:** Does a graphical client replace the staging area?

**Answer:** No. It provides a visual interface for the same Git index and operations.

**Check:** Confirm the current branch, staging state, and recent history with **git status -sb** and **git log --oneline**.

## Terminal coding challenge - solved

**Task:** Review a modified file, stage only one hunk, commit it, and verify the commit in history.

**Solution:**

~~~sh
git diff
git add -p
git diff --cached
git commit -m "Update one paragraph"
git show --stat HEAD
~~~

**Verification:** Inspect the resulting files, branch, or commit. For history changes, verify the new graph and ensure shared history was not rewritten unexpectedly.

## Remember

Review the effect before committing or undoing work. Prefer a new corrective commit when others may already depend on the published history.

## References

- [GitHub Desktop documentation](https://docs.github.com/en/desktop)
