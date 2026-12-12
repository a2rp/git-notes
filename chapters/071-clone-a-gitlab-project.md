# Chapter 071 - Clone a GitLab Project

## Core idea

Clone makes a complete local working repository and configures origin. Choose the right project URL, branch, and destination folder. A shallow clone saves bandwidth but omits most history, which may limit blame, bisect, or history inspection until more commits are fetched.

## Command examples

~~~sh
git clone https://gitlab.example/team/project.git
git clone --branch main https://gitlab.example/team/project.git local-project
git clone --depth 1 https://gitlab.example/team/project.git quick-checkout
git -C local-project remote -v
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

**Question:** What capability can a shallow clone limit?

**Answer:** History-based operations may lack earlier commits until the missing history is fetched.

**Check:** Confirm the branch, remote, and outgoing commits with **git status -sb**, **git remote -v**, and **git log**.

## Terminal coding challenge - solved

**Task:** Clone a project to a named folder and inspect its origin and current branch.

**Solution:**

~~~sh
git clone https://gitlab.example/team/project.git notes-copy
git -C notes-copy remote -v
git -C notes-copy status -sb
~~~

**Verification:** Review the proposed diff against the target and confirm the hosted request names the intended source and destination branches.

## Remember

A review request is a collaboration step around Git commits. Keep the branch focused and the description useful to reviewers.

## References

- [Clone a Git repository](https://docs.gitlab.com/topics/git/clone/)
