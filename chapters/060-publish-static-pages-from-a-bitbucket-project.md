# Chapter 060 - Publish Static Pages from a Project

## Core idea

Static-page hosting serves checked-in or built HTML, CSS, and JavaScript. Keep source and output directories clear, confirm the configured branch and folder, and check relative paths under a project subpath. Do not commit private configuration or generated secrets.

## Command examples

~~~sh
git status --short
git add site/index.html site/styles.css
git commit -m "Add documentation pages"
git push origin main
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

**Question:** Why test a page under its project path rather than only at the domain root?

**Answer:** Root-relative links can point outside the project subpath and fail after deployment.

**Check:** Verify remotes with **git remote -v**, branch state with **git status -sb**, and the staged change with **git diff --cached**.

## Terminal coding challenge - solved

**Task:** Prepare a small static documentation folder and commit its entry page and stylesheet.

**Solution:**

~~~sh
mkdir -p site
printf "<h1>Project guide</h1>\\n" > site/index.html
printf "body { font-family: sans-serif; }\\n" > site/styles.css
git add site
git commit -m "Add project guide source"
~~~

**Verification:** Confirm the expected branch and remote tracking relationship, then inspect the hosted project state.

## Remember

Use the hosting platform for project settings and review, and use Git history to track exactly what changed.

## References

- [Bitbucket Pipelines](https://support.atlassian.com/bitbucket-cloud/docs/get-started-with-bitbucket-pipelines/)
