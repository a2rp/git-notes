# Chapter 030 - Use a Review-Based Hosting Flow

## Core idea

A review-based flow keeps the main branch stable. Create a short-lived branch, make a focused commit, push it, open a review request, discuss and update the branch, then merge after required checks pass. Delete the branch after merge if it is no longer needed.

## Command examples

~~~sh
git switch -c feature/settings
git add .
git commit -m "Add settings page"
git push -u origin feature/settings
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

**Question:** Why open a review request instead of pushing directly to the shared main branch?

**Answer:** Review allows discussion, automated checks, and controlled integration before changes reach the stable branch.

**Check:** Confirm the current branch and its upstream with **git status -sb** and **git branch -vv**.

## Terminal coding challenge - solved

**Task:** Prepare a focused change on a feature branch and publish it for review.

**Solution:**

~~~sh
git switch -c feature/settings
git add .
git commit -m "Add settings page"
git push -u origin feature/settings
~~~

**Verification:** Inspect the resulting files, branch, or remote refs. A hosted workflow should also be checked in the hosting project's branch and review views.

## Remember

Collaborative changes are safer when branches are focused, review is clear, and the stable branch stays protected.

## References

- [GitHub pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests)
