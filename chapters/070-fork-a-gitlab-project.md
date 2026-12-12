# Chapter 070 - Fork a Project for Independent Contribution

## Core idea

A fork is a writable copy under your account or group. Configure the fork as origin and the source as upstream, fetch source updates, and branch from the correct base. Push your work to the fork and open a merge request against the original project.

## Command examples

~~~sh
git remote add upstream git@gitlab.example:source/project.git
git remote -v
git fetch upstream
git switch -c fix/issue upstream/main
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

**Question:** Why should a contribution usually be pushed to your fork?

**Answer:** You can publish changes without direct write access to the source project.

**Check:** Confirm the branch, remote, and outgoing commits with **git status -sb**, **git remote -v**, and **git log**.

## Terminal coding challenge - solved

**Task:** Add an upstream source remote, branch from its main line, and verify the branch before editing.

**Solution:**

~~~sh
git remote add upstream git@gitlab.example:source/project.git
git fetch upstream
git switch -c fix/issue upstream/main
git status -sb
~~~

**Verification:** Review the proposed diff against the target and confirm the hosted request names the intended source and destination branches.

## Remember

A review request is a collaboration step around Git commits. Keep the branch focused and the description useful to reviewers.

## References

- [Fork a project](https://docs.gitlab.com/user/project/repository/forking_workflow/)
