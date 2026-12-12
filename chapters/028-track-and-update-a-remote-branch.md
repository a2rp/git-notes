# Chapter 028 - Track and Update a Remote Branch

## Core idea

A local tracking branch has an upstream remote branch. This relationship lets status report ahead/behind counts and lets pull or push infer a destination. Create a local branch from the fetched remote ref, then integrate updates deliberately.

## Command examples

~~~sh
git fetch origin
git switch --track -c feature/search origin/feature/search
git status -sb
git branch -vv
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

**Question:** What does the upstream relationship provide?

**Answer:** It records the remote branch a local branch compares with and normally pulls from or pushes to.

**Check:** Confirm the current branch and its upstream with **git status -sb** and **git branch -vv**.

## Terminal coding challenge - solved

**Task:** Create a local tracking branch for an existing remote feature branch and inspect its upstream.

**Solution:**

~~~sh
git fetch origin
git switch --track -c feature/search origin/feature/search
git branch -vv
~~~

**Verification:** Inspect the resulting files, branch, or remote refs. A hosted workflow should also be checked in the hosting project's branch and review views.

## Remember

Collaborative changes are safer when branches are focused, review is clear, and the stable branch stays protected.

## References

- [git fetch](https://git-scm.com/docs/git-fetch)
