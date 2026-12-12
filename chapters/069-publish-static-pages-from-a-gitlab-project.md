# Chapter 069 - Publish Static Pages from a Project

## Core idea

A static site deployment builds or selects HTML, CSS, JavaScript, and assets, then serves the generated output. Keep source and build output distinct, make the pipeline produce the expected artifact directory, and test relative URLs under the project path.

## Command examples

~~~sh
git add public/index.html public/styles.css
git commit -m "Add static documentation"
git push origin main
git status -sb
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

**Question:** What must a static-site pipeline make available to the publishing step?

**Answer:** The generated site files in the configured output artifact or directory.

**Check:** Verify the branch and outgoing changes with **git status -sb** and **git diff origin/main...HEAD**.

## Terminal coding challenge - solved

**Task:** Prepare a minimal static site directory and commit its entry page and stylesheet.

**Solution:**

~~~sh
mkdir -p public
printf "<h1>Project notes</h1>\\n" > public/index.html
printf "body { color: #222; }\\n" > public/styles.css
git add public
git commit -m "Add static project source"
~~~

**Verification:** Inspect the committed files and branch. Confirm that the hosted workflow points to the intended output and target branch.

## Remember

The exact interface may vary, but reviewable branches, reproducible builds, and clear diffs remain the same Git habits.

## References

- [GitLab Pages](https://docs.gitlab.com/user/project/pages/)
