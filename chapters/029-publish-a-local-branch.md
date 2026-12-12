# Chapter 029 - Publish a Local Branch

## Core idea

A newly created local branch is not automatically visible to collaborators. Push it with -u to publish it and establish tracking. After review and merge, delete the local and remote branch when no longer needed.

## Command examples

~~~sh
git switch -c feature/export
git push -u origin feature/export
git branch -vv
git push origin --delete feature/export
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

**Question:** Why is -u useful on the first push?

**Answer:** It sets the upstream so future pushes from that branch can use the configured destination.

**Check:** Confirm the current branch and its upstream with **git status -sb** and **git branch -vv**.

## Terminal coding challenge - solved

**Task:** Publish a branch and verify it has an upstream tracking reference.

**Solution:**

~~~sh
git switch -c feature/export
git push -u origin feature/export
git status -sb
~~~

**Verification:** Inspect the resulting files, branch, or remote refs. A hosted workflow should also be checked in the hosting project's branch and review views.

## Remember

Collaborative changes are safer when branches are focused, review is clear, and the stable branch stays protected.

## References

- [git push](https://git-scm.com/docs/git-push)
