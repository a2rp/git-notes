# Chapter 068 - Work with Branches in a Hosted Project

## Core idea

Branches isolate work and allow independent review. Fetch the latest target branch, create a feature branch from it, commit focused changes, and set upstream on the first push. Branch protection may require reviews or successful pipelines before merge.

## Command examples

~~~sh
git fetch origin
git switch -c feature/api origin/main
git push -u origin feature/api
git branch -vv
~~~

Hosted settings control access, branch protection, and deployment. Git commands manage local snapshots and remote references. Confirm the project and target branch before publishing.

## Worked explanation

Use a feature branch for reviewable work. Inspect outgoing commits and diffs, run required tests, then use the hosted interface to request review or configure deployment. Keep generated output reproducible.

## Common mistakes

- Editing the wrong branch through a browser editor.
- Pushing before required tests are complete.
- Using paths that work at a domain root but fail under a project subpath.
- Confusing a merge request with a direct push.

## Exercises - solved

**Question:** What does branch protection help enforce?

**Answer:** Rules such as review approval, passing checks, and restricted direct pushes to important branches.

**Check:** Verify the branch and outgoing changes with **git status -sb** and **git diff origin/main...HEAD**.

## Terminal coding challenge - solved

**Task:** Create a feature branch from the latest remote main and publish it with tracking.

**Solution:**

~~~sh
git fetch origin
git switch -c feature/api origin/main
git push -u origin feature/api
~~~

**Verification:** Inspect the committed files and branch. Confirm that the hosted workflow points to the intended output and target branch.

## Remember

The exact interface may vary, but reviewable branches, reproducible builds, and clear diffs remain the same Git habits.

## References

- [GitLab branches](https://docs.gitlab.com/user/project/repository/branches/)
