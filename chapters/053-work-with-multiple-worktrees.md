# Chapter 053 - Work on Multiple Branches with Worktrees

## Core idea

A worktree checks out another branch in a separate directory while sharing the same repository object database. It is useful for reviewing a branch or running tests without stashing current edits. A branch cannot normally be checked out in two worktrees simultaneously.

## Command examples

~~~sh
git worktree list
git worktree add ../project-review review/topic
git worktree remove ../project-review
git worktree prune
~~~

The exact output depends on repository state and host configuration. Verify the destination, selected branch, and current authentication before changing remote settings.

## Worked explanation

The commands illustrate the local Git side of the workflow. Hosted permissions and account settings are configured separately. Inspect the remote and resulting repository metadata before pushing or updating nested history.

## Common mistakes

- Assuming nested repositories or linked worktrees behave like copied folders.
- Updating a nested repository without committing the new pinned revision in the parent.
- Confusing fetch URLs, push URLs, and local tracking branches.
- Registering or sharing a private key instead of the public key.

## Exercises - solved

**Question:** What is shared between linked worktrees?

**Answer:** The repository object database and most repository metadata are shared, while each worktree has its own checked-out files and index.

**Check:** Verify the repository metadata with **git status**, **git remote -v**, or the submodule/worktree inspection command.

## Terminal coding challenge - solved

**Task:** Create a separate worktree for an existing review branch, inspect it, then remove it safely.

**Solution:**

~~~sh
git worktree add ../project-review review/topic
git -C ../project-review status -sb
git worktree remove ../project-review
git worktree list
~~~

**Verification:** Inspect the resulting repository state and confirm that no secret material or unintended destination was added.

## Remember

A hosted service stores and coordinates Git objects; your local repository still controls its own working tree, commits, and configuration.

## References

- [git worktree](https://git-scm.com/docs/git-worktree)
