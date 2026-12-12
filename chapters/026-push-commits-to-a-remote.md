# Chapter 026 - Push Local Commits to a Remote

## Core idea

Push publishes reachable local commits to a remote branch. The first push commonly sets an upstream with -u. A rejected push often means the remote has commits you do not have; fetch and inspect before integrating. Force pushing can overwrite remote work and must be coordinated.

## Command examples

~~~sh
git status -sb
git push -u origin main
git push
git ls-remote --heads origin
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

**Question:** What should you do after a non-fast-forward rejection?

**Answer:** Fetch and inspect the remote changes, integrate them safely, test, then retry the push.

**Check:** Confirm the configured remote and current branch with **git remote -v** and **git status -sb**.

## Terminal coding challenge - solved

**Task:** Publish a new feature branch and set its upstream tracking reference.

**Solution:**

~~~sh
git switch -c feature/report
git push -u origin feature/report
git branch -vv
~~~

**Verification:** Inspect the command result and repository status. A remote operation should be confirmed with the matching remote-ref or tracking command.

## Remember

A remote is a destination, not a backup by itself. Confirm what is published, protect credentials, and coordinate changes to shared branches.

## References

- [git push](https://git-scm.com/docs/git-push)
