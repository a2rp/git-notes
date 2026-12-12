# Chapter 072 - Send a Merge Request

## Core idea

A merge request proposes merging a source branch into a target branch. Push the branch, review the diff against its merge base, describe the change and checks, and request reviewers. Address feedback and wait for required pipelines before merging.

## Command examples

~~~sh
git push -u origin feature/cache
git diff origin/main...HEAD
git log --oneline origin/main..HEAD
git status -sb
~~~

Check the selected source project, destination branch, and account permissions before changing remote state. The hosted page may call a review request a merge request; the purpose is to review a proposed branch integration.

## Worked explanation

Keep a fork as the writable destination and the source as the upstream when you lack direct write access. Compare the feature branch with the intended target, explain the change, and let required review and automated checks complete.

## Common mistakes

- Pushing a contribution to the source rather than the fork.
- Choosing the wrong target branch.
- Requesting review before the branch is pushed or the diff is checked.
- Treating a shallow history as if it contained all commits.

## Exercises - solved

**Question:** What should you verify before requesting a merge?

**Answer:** The target branch, complete diff, passing required checks, and absence of unintended files or secrets.

**Check:** Confirm the branch, remote, and outgoing commits with **git status -sb**, **git remote -v**, and **git log**.

## Terminal coding challenge - solved

**Task:** Publish a feature branch and gather its diff and commit list for a merge request description.

**Solution:**

~~~sh
git push -u origin feature/cache
git diff origin/main...HEAD
git log --oneline origin/main..HEAD
~~~

**Verification:** Review the proposed diff against the target and confirm the hosted request names the intended source and destination branches.

## Remember

A review request is a collaboration step around Git commits. Keep the branch focused and the description useful to reviewers.

## References

- [Merge requests](https://docs.gitlab.com/user/project/merge_requests/)
