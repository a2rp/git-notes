# Chapter 054 - Manage Advanced Remote Configurations

## Core idea

A repository can have multiple named remotes and separate fetch and push URLs. Fetch refspecs map remote refs to local remote-tracking refs. Inspect configuration before changing it. Pruning removes stale tracking refs, not local branches.

## Command examples

~~~sh
git remote show origin
git remote get-url --all origin
git config --get-regexp remote
git fetch --prune origin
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

**Question:** Can one remote have different fetch and push destinations?

**Answer:** Yes. Git supports separate push URLs, but verify them carefully to avoid publishing to the wrong project.

**Check:** Verify the repository metadata with **git status**, **git remote -v**, or the submodule/worktree inspection command.

## Terminal coding challenge - solved

**Task:** Inspect every remote and list its fetch and push URLs before publishing.

**Solution:**

~~~sh
git remote -v
git remote get-url --all origin
git config --get-regexp remote
~~~

**Verification:** Inspect the resulting repository state and confirm that no secret material or unintended destination was added.

## Remember

A hosted service stores and coordinates Git objects; your local repository still controls its own working tree, commits, and configuration.

## References

- [git config](https://git-scm.com/docs/git-config)
