# Chapter 059 - Work with Branches in a Hosted Project

## Core idea

Feature branches isolate work from the stable branch. Fetch before creating a branch from shared work, use a descriptive name, and set upstream on the first push. Delete merged branches only after confirming they contain no unique work.

## Command examples

~~~sh
git fetch origin
git switch -c feature/search origin/main
git push -u origin feature/search
git branch -vv
~~~

Hosted settings control permissions and deployment, while Git commands manage local commits and remote references. Check the selected project and branch before publishing.

## Worked explanation

Keep the source project and your writable copy distinct. Inspect remotes, create a focused branch, review the diff, and publish only the intended change. Follow branch protections and review requirements configured for the project.

## Common mistakes

- Pushing to the source project instead of the personal fork.
- Editing the default branch when policy expects a feature branch.
- Assuming a hosted editor bypasses review rules.
- Using root-relative asset paths that fail under a project subpath.

## Exercises - solved

**Question:** Why create a branch from the fetched main reference?

**Answer:** It starts the feature from the latest known shared baseline rather than an outdated local copy.

**Check:** Verify remotes with **git remote -v**, branch state with **git status -sb**, and the staged change with **git diff --cached**.

## Terminal coding challenge - solved

**Task:** Create and publish a branch from the latest remote main.

**Solution:**

~~~sh
git fetch origin
git switch -c feature/search origin/main
git push -u origin feature/search
~~~

**Verification:** Confirm the expected branch and remote tracking relationship, then inspect the hosted project state.

## Remember

Use the hosting platform for project settings and review, and use Git history to track exactly what changed.

## References

- [Bitbucket branches](https://support.atlassian.com/bitbucket-cloud/docs/branch-a-repository/)
