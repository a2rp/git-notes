# Chapter 025 - Pull Updates from a Remote

## Core idea

Fetch obtains remote commits; integration updates the current branch. git pull combines these steps. Use --ff-only when you want the update to stop instead of creating a merge if local and remote history diverged. Inspect status before pulling with local edits.

## Command examples

~~~sh
git fetch origin
git log --oneline --left-right HEAD...origin/main
git pull --ff-only
git status -sb
~~~

The exact output depends on repository state. Use **git status** to see the current state and **git diff** to inspect content changes before recording or discarding them.

## Worked explanation

Treat each command as an operation on a specific layer: working files, staging index, local history, or remote refs. The examples show how to inspect the current state, perform the requested action, and verify the outcome.

## Common mistakes

- Running the command from a different repository than intended.
- Confusing authentication with repository authorization.
- Skipping the inspection step before an operation that changes remote state.
- Reusing a sample URL without replacing the host, owner, and project.

## Exercises - solved

**Question:** What does --ff-only do when branches diverged?

**Answer:** It refuses to integrate them instead of creating a merge commit, leaving you to choose how to reconcile the histories.

**Check:** Confirm the configured remote and current branch with **git remote -v** and **git status -sb**.

## Terminal coding challenge - solved

**Task:** Fetch first, inspect commits on each side, then fast-forward if possible.

**Solution:**

~~~sh
git fetch origin
git log --oneline --left-right HEAD...origin/main
git pull --ff-only
~~~

**Verification:** Inspect the command result and repository status. A remote operation should be confirmed with the matching remote-ref or tracking command.

## Remember

A remote is a destination, not a backup by itself. Confirm what is published, protect credentials, and coordinate changes to shared branches.

## References

- [git pull](https://git-scm.com/docs/git-pull)
