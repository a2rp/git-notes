# Chapter 064 - Start a GitLab Project

## Core idea

A hosted project stores Git history and may add issues, merge requests, pipelines, and access controls. Decide whether to create an empty remote or initialize it with a README. For an existing local history, an empty remote avoids unrelated initial commits; then add origin and push.

## Command examples

~~~sh
git remote add origin https://gitlab.example/team/project.git
git branch -M main
git push -u origin main
git remote show origin
~~~

The exact output depends on account permissions and repository state. Confirm that the selected project path and branch are correct before editing or publishing.

## Worked explanation

The hosting interface manages project settings and reviews. Git manages local snapshots and branch references. Keep these roles clear: inspect local status, review the outgoing diff, and then publish the intended branch.

## Common mistakes

- Cloning or pushing to a similarly named but incorrect project.
- Treating a successful login as proof of write access.
- Committing directly to a protected default branch.
- Publishing secrets in project files or command output.

## Exercises - solved

**Question:** What should you check before pushing an existing local repository to a newly created project?

**Answer:** Whether the remote already has a README or other initial commit, and whether the branch names and histories align.

**Check:** Verify the remote and upstream with **git remote -v** and **git status -sb**.

## Terminal coding challenge - solved

**Task:** Connect a local main branch to an empty hosted project and verify upstream.

**Solution:**

~~~sh
git remote add origin https://gitlab.example/team/project.git
git branch -M main
git push -u origin main
git status -sb
~~~

**Verification:** Inspect the branch, destination URL, and outgoing commits before creating a review or pushing.

## Remember

Use the hosting project for access control and collaboration, but keep a reviewable local Git history for every change.

## References

- [Create a GitLab project](https://docs.gitlab.com/user/project/)
