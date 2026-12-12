# Chapter 035 - Send a Review Request

## Core idea

A review request proposes integrating a branch into a target branch. Push the branch first, describe the problem and solution, link relevant context within the project, and request reviewers. Respond to feedback with focused commits and rerun checks before merge.

## Command examples

~~~sh
git push -u origin feature/settings
git log --oneline origin/main..HEAD
git diff origin/main...HEAD
git status -sb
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

**Question:** What should a useful review description explain?

**Answer:** The user-visible problem, the change made, important implementation choices, and how it was checked.

**Check:** Confirm the current branch, staging state, and recent history with **git status -sb** and **git log --oneline**.

## Terminal coding challenge - solved

**Task:** Publish a branch and produce a concise review summary from the branch diff.

**Solution:**

~~~sh
git push -u origin feature/settings
git diff origin/main...HEAD
git log --oneline origin/main..HEAD
~~~

**Verification:** Inspect the resulting files, branch, or commit. For history changes, verify the new graph and ensure shared history was not rewritten unexpectedly.

## Remember

Review the effect before committing or undoing work. Prefer a new corrective commit when others may already depend on the published history.

## References

- [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
