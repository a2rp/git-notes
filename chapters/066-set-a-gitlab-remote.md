# Chapter 066 - Set a GitLab Remote

## Core idea

Set the remote URL to the correct project path using either SSH or HTTPS. Verify the URL and permissions before pushing. If a remote already exists, set-url changes it without deleting local branches or commits.

## Command examples

~~~sh
git remote add origin git@gitlab.example:team/project.git
git remote set-url origin https://gitlab.example/team/project.git
git remote -v
git ls-remote origin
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

**Question:** Does changing a GitLab remote URL erase local work?

**Answer:** No. It changes the connection address; local branches, files, and commits remain.

**Check:** Verify the remote and upstream with **git remote -v** and **git status -sb**.

## Terminal coding challenge - solved

**Task:** Configure the SSH URL for origin and confirm fetch and push destinations.

**Solution:**

~~~sh
git remote set-url origin git@gitlab.example:team/project.git
git remote -v
git ls-remote origin
~~~

**Verification:** Inspect the branch, destination URL, and outgoing commits before creating a review or pushing.

## Remember

Use the hosting project for access control and collaboration, but keep a reviewable local Git history for every change.

## References

- [Git remotes](https://docs.gitlab.com/topics/git/)
