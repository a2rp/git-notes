# Chapter 058 - Edit Code Through the Hosted Project Interface

## Core idea

A small edit can be made in the hosted file editor. Choose the correct branch, review the diff, and commit directly only when branch policy allows it. For shared projects, create a feature branch and send the change for review instead.

## Command examples

~~~sh
git switch -c docs/update-readme
git add README.md
git commit -m "Clarify project setup"
git push -u origin docs/update-readme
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

**Question:** Why check the selected branch before editing through a hosted interface?

**Answer:** A direct edit may commit immediately to the wrong shared branch or violate branch protection.

**Check:** Verify remotes with **git remote -v**, branch state with **git status -sb**, and the staged change with **git diff --cached**.

## Terminal coding challenge - solved

**Task:** Create a documentation branch, commit a focused edit, and publish the branch for review.

**Solution:**

~~~sh
git switch -c docs/update-readme
git add README.md
git commit -m "Clarify project setup"
git push -u origin docs/update-readme
~~~

**Verification:** Confirm the expected branch and remote tracking relationship, then inspect the hosted project state.

## Remember

Use the hosting platform for project settings and review, and use Git history to track exactly what changed.

## References

- [Edit files in Bitbucket](https://support.atlassian.com/bitbucket-cloud/docs/edit-a-file/)
