# Chapter 057 - Set Up a Bitbucket Remote

## Core idea

Connect a local repository to a Bitbucket project by adding its HTTPS or SSH clone address as a remote. Confirm the owner and repository path exactly. If the project already contains an initial commit, fetch before pushing and reconcile histories deliberately.

## Command examples

~~~sh
git remote add origin git@bitbucket.org:team/project.git
git remote -v
git push -u origin main
git remote show origin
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

**Question:** What does origin represent in this setup?

**Answer:** It is a local nickname for the Bitbucket repository URL; the name can be changed.

**Check:** Verify remotes with **git remote -v**, branch state with **git status -sb**, and the staged change with **git diff --cached**.

## Terminal coding challenge - solved

**Task:** Set an SSH origin and verify its fetch and push URLs.

**Solution:**

~~~sh
git remote add origin git@bitbucket.org:team/project.git
git remote -v
~~~

**Verification:** Confirm the expected branch and remote tracking relationship, then inspect the hosted project state.

## Remember

Use the hosting platform for project settings and review, and use Git history to track exactly what changed.

## References

- [Bitbucket remote repositories](https://support.atlassian.com/bitbucket-cloud/docs/push-back-to-your-repository/)
