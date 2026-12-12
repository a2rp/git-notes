# Chapter 055 - Start a Hosted Code Project

## Core idea

A hosted project provides a shared remote repository, access control, issues or review tools, and optional automation. Decide whether the remote begins empty or contains an initial commit. When local history already exists, create an empty remote to avoid unrelated initial histories, then connect and push.

## Command examples

~~~sh
git remote add origin https://host.example/workspace/project.git
git branch -M main
git push -u origin main
git remote show origin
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

**Question:** Why can initializing both local and hosted repositories cause a first-push conflict?

**Answer:** Each may contain a different initial commit, creating unrelated histories that need deliberate integration.

**Check:** Verify the repository metadata with **git status**, **git remote -v**, or the submodule/worktree inspection command.

## Terminal coding challenge - solved

**Task:** Connect an existing local repository to an empty hosted project and publish main.

**Solution:**

~~~sh
git remote add origin https://host.example/workspace/project.git
git branch -M main
git push -u origin main
~~~

**Verification:** Inspect the resulting repository state and confirm that no secret material or unintended destination was added.

## Remember

A hosted service stores and coordinates Git objects; your local repository still controls its own working tree, commits, and configuration.

## References

- [GitHub repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)
