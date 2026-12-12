# Chapter 052 - Use Submodules for Nested Repositories

## Core idea

A submodule records another repository at a specific commit inside the parent project. The parent stores a gitlink and a path to submodule metadata; it does not automatically store the nested files. Clone with recursive initialization or initialize existing submodules explicitly.

## Command examples

~~~sh
git submodule add https://host.example/team/library.git vendor/library
git submodule status
git submodule update --init --recursive
git diff --submodule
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

**Question:** Why can a fresh clone show an empty submodule directory?

**Answer:** The parent records the selected nested commit, but the clone must initialize and fetch that repository separately.

**Check:** Verify the repository metadata with **git status**, **git remote -v**, or the submodule/worktree inspection command.

## Terminal coding challenge - solved

**Task:** Add a nested repository, commit the parent metadata, and verify its pinned revision.

**Solution:**

~~~sh
git submodule add https://host.example/team/library.git vendor/library
git status --short
git diff --submodule
git add .gitmodules vendor/library
git commit -m "Add library submodule"
~~~

**Verification:** Inspect the resulting repository state and confirm that no secret material or unintended destination was added.

## Remember

A hosted service stores and coordinates Git objects; your local repository still controls its own working tree, commits, and configuration.

## References

- [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
