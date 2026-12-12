# Chapter 062 - Clone a Bitbucket Repository

## Core idea

Copy the clone address for the intended project and clone it into a local directory. Git configures origin automatically. Choose SSH or HTTPS according to the authentication setup, then verify branch, remote, and working-tree state.

## Command examples

~~~sh
git clone git@bitbucket.org:team/project.git
git -C project status -sb
git -C project remote -v
git -C project branch -a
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

**Question:** What local remote name does a normal clone create?

**Answer:** It normally creates origin pointing to the cloned source.

**Check:** Verify the remote and upstream with **git remote -v** and **git status -sb**.

## Terminal coding challenge - solved

**Task:** Clone a project into a named folder and verify its origin and checked-out branch.

**Solution:**

~~~sh
git clone git@bitbucket.org:team/project.git practice-project
git -C practice-project remote -v
git -C practice-project status -sb
~~~

**Verification:** Inspect the branch, destination URL, and outgoing commits before creating a review or pushing.

## Remember

Use the hosting project for access control and collaboration, but keep a reviewable local Git history for every change.

## References

- [Clone a repository](https://support.atlassian.com/bitbucket-cloud/docs/clone-a-repository/)
