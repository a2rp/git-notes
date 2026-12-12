# Chapter 034 - Clone a Repository

## Core idea

Clone creates a local repository with remote configuration and checked-out files. A normal clone fetches history and configures origin. Shallow clones reduce downloaded history but limit history-dependent operations until more commits are fetched.

## Command examples

~~~sh
git clone https://host.example/team/project.git
git clone --branch main https://host.example/team/project.git project-main
git clone --depth 1 https://host.example/team/project.git quick-copy
git -C project-main status -sb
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

**Question:** What does a clone configure by default?

**Answer:** It creates a local repository, checks out the selected branch, and typically names the source remote origin.

**Check:** Confirm the current branch, staging state, and recent history with **git status -sb** and **git log --oneline**.

## Terminal coding challenge - solved

**Task:** Clone a project into a chosen directory, inspect the branch and remote, and verify a clean tree.

**Solution:**

~~~sh
git clone https://host.example/team/project.git practice-copy
git -C practice-copy remote -v
git -C practice-copy status -sb
~~~

**Verification:** Inspect the resulting files, branch, or commit. For history changes, verify the new graph and ensure shared history was not rewritten unexpectedly.

## Remember

Review the effect before committing or undoing work. Prefer a new corrective commit when others may already depend on the published history.

## References

- [git clone](https://git-scm.com/docs/git-clone)
