# Chapter 033 - Fork a Repository for Independent Work

## Core idea

A fork is a server-side copy under another account or workspace. Clone the fork as origin, add the original project as upstream, fetch updates, and publish feature branches to the fork. A fork does not automatically receive future changes from the source.

## Command examples

~~~sh
git remote add upstream https://host.example/original/project.git
git remote -v
git fetch upstream
git switch -c feature/contribution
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

**Question:** Why add an upstream remote to a fork clone?

**Answer:** It gives the local repository a named connection for fetching the original project updates.

**Check:** Confirm the current branch, staging state, and recent history with **git status -sb** and **git log --oneline**.

## Terminal coding challenge - solved

**Task:** Configure origin for your fork and upstream for the source, then list both.

**Solution:**

~~~sh
git remote add upstream https://host.example/original/project.git
git remote -v
git fetch upstream
~~~

**Verification:** Inspect the resulting files, branch, or commit. For history changes, verify the new graph and ensure shared history was not rewritten unexpectedly.

## Remember

Review the effect before committing or undoing work. Prefer a new corrective commit when others may already depend on the published history.

## References

- [Fork a repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)
