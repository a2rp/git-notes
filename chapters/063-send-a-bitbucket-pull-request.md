# Chapter 063 - Send a Pull Request for a Bitbucket Branch

## Core idea

A pull request proposes integrating a source branch into a target branch. Push the source branch, compare the changes against the target, explain purpose and testing, then request reviewers. Keep follow-up fixes on the source branch so the review updates coherently.

## Command examples

~~~sh
git push -u origin feature/export
git diff origin/main...HEAD
git log --oneline origin/main..HEAD
git status -sb
~~~

The exact output depends on account permissions and repository state. Confirm that the selected project path and branch are correct before editing or publishing.

## Worked explanation

The hosting interface manages project settings and reviews. Git manages local snapshots and branch references. Keep these roles clear: inspect local status, review the outgoing diff, and then publish the intended branch.

## Common mistakes

- Cloning or pushing to a similarly named but incorrect project.
- Treating a successful login as proof of write access.
- Committing directly to a protected default branch.
- Publishing secrets in project files or command output.

## Exercises - solved

**Question:** What does the three-dot diff compare for a feature review?

**Answer:** It shows changes introduced on the feature side since the branches diverged from their merge base.

**Check:** Verify the remote and upstream with **git remote -v** and **git status -sb**.

## Terminal coding challenge - solved

**Task:** Publish a feature branch and prepare a review summary based on its diff and commits.

**Solution:**

~~~sh
git push -u origin feature/export
git diff origin/main...HEAD
git log --oneline origin/main..HEAD
~~~

**Verification:** Inspect the branch, destination URL, and outgoing commits before creating a review or pushing.

## Remember

Use the hosting project for access control and collaboration, but keep a reviewable local Git history for every change.

## References

- [Create a pull request](https://support.atlassian.com/bitbucket-cloud/docs/create-a-pull-request/)
