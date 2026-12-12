# Chapter 027 - Understand Remote-Tracking Branches

## Core idea

A remote-tracking branch records the last fetched location of a branch on a remote. It is updated by fetch, not by editing it directly. Fetch regularly and prune references to branches deleted upstream when appropriate.

## Command examples

~~~sh
git fetch origin
git branch -r
git branch -a
git fetch --prune origin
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

**Question:** Can you commit directly on origin/main?

**Answer:** No. It is a remote-tracking reference; switch to a local branch that tracks it.

**Check:** Confirm the current branch and its upstream with **git status -sb** and **git branch -vv**.

## Terminal coding challenge - solved

**Task:** Fetch and list local and remote branches, then remove stale remote-tracking references.

**Solution:**

~~~sh
git fetch --prune origin
git branch -a
~~~

**Verification:** Inspect the resulting files, branch, or remote refs. A hosted workflow should also be checked in the hosting project's branch and review views.

## Remember

Collaborative changes are safer when branches are focused, review is clear, and the stable branch stays protected.

## References

- [Remote branches](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)
