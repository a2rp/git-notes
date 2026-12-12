# Chapter 067 - Edit Code Through a Hosted Project Interface

## Core idea

A hosted web editor supports quick file changes and commit creation. Select the correct branch, review the diff, and use a feature branch when the default branch is protected. For substantial changes, clone locally, test, and push a reviewable branch.

## Command examples

~~~sh
git switch -c docs/example
git add README.md
git commit -m "Improve setup notes"
git push -u origin docs/example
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

**Question:** When is local editing preferable to a quick web edit?

**Answer:** When changes require tests, multiple files, tooling, or careful conflict handling.

**Check:** Verify the branch and outgoing changes with **git status -sb** and **git diff origin/main...HEAD**.

## Terminal coding challenge - solved

**Task:** Make a small documentation change on a branch and publish it for review.

**Solution:**

~~~sh
git switch -c docs/example
git add README.md
git commit -m "Improve setup notes"
git push -u origin docs/example
~~~

**Verification:** Inspect the committed files and branch. Confirm that the hosted workflow points to the intended output and target branch.

## Remember

The exact interface may vary, but reviewable branches, reproducible builds, and clear diffs remain the same Git habits.

## References

- [Web IDE](https://docs.gitlab.com/user/project/web_ide/)
