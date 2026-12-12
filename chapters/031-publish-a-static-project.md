# Chapter 031 - Publish a Static Project

## Core idea

Static project hosting serves files such as HTML, CSS, JavaScript, and images. A deployment source may be a selected branch and folder or an automated build artifact. Keep generated output and source layout consistent, and check that asset paths work from a project subpath.

## Command examples

~~~sh
git status --short
git add index.html assets/site.css
git commit -m "Add static landing page"
git push origin main
~~~

The exact output depends on repository state. Use **git status** to see the current state and **git diff** to inspect content changes before recording or discarding them.

## Worked explanation

Treat each command as an operation on a specific layer: working files, staging index, local history, or remote refs. The examples show how to inspect the current state, perform the requested action, and verify the outcome.

## Common mistakes

- Running the command from a different repository than intended.
- Confusing authentication with repository authorization.
- Skipping the inspection step before an operation that changes remote state.
- Reusing sample branch or path names without checking the actual project.

## Exercises - solved

**Question:** Why can a root-relative asset path fail on a project site hosted below a subpath?

**Answer:** It points to the domain root rather than the project folder; use a path that matches the deployment base.

**Check:** Confirm the current branch and its upstream with **git status -sb** and **git branch -vv**.

## Terminal coding challenge - solved

**Task:** Prepare a static page with a relative stylesheet and commit the source files.

**Solution:**

~~~sh
mkdir site
printf "<h1>Welcome</h1>\\n" > site/index.html
git add site
git commit -m "Add static site source"
~~~

**Verification:** Inspect the resulting files, branch, or remote refs. A hosted workflow should also be checked in the hosting project's branch and review views.

## Remember

Collaborative changes are safer when branches are focused, review is clear, and the stable branch stays protected.

## References

- [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages)
