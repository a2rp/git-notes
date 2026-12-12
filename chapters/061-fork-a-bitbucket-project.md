# Chapter 061 - Fork a Project for Independent Contribution

## Core idea

A fork gives you an independently writable copy. Keep the fork as origin and the original project as upstream. Fetch upstream changes, create a feature branch from the appropriate base, push to your fork, and request integration into the original project.

## Command examples

~~~sh
git remote add upstream git@bitbucket.org:source/project.git
git remote -v
git fetch upstream
git push -u origin feature/fix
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

**Question:** Why push a contribution branch to the fork?

**Answer:** The contributor can publish changes without direct write access to the source repository.

**Check:** Verify remotes with **git remote -v**, branch state with **git status -sb**, and the staged change with **git diff --cached**.

## Terminal coding challenge - solved

**Task:** Configure a fork and source remote, fetch source history, and publish a feature branch to the fork.

**Solution:**

~~~sh
git remote add upstream git@bitbucket.org:source/project.git
git fetch upstream
git switch -c feature/fix upstream/main
git push -u origin feature/fix
~~~

**Verification:** Confirm the expected branch and remote tracking relationship, then inspect the hosted project state.

## Remember

Use the hosting platform for project settings and review, and use Git history to track exactly what changed.

## References

- [Fork a repository in Bitbucket](https://support.atlassian.com/bitbucket-cloud/docs/fork-a-repository/)
