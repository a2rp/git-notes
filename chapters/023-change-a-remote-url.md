# Chapter 023 - Set or Change a Remote URL

## Core idea

A remote name maps to a fetch and push URL. Change the URL without deleting local commits, then verify both fetch and push destinations. Choose HTTPS or SSH deliberately and ensure the authenticated account has appropriate repository permissions.

## Command examples

~~~sh
git remote set-url origin https://host.example/team/project.git
git remote get-url origin
git remote -v
git remote set-url origin git@host.example:team/project.git
~~~

The exact output depends on repository state. Use **git status** to see the current state and **git diff** to inspect content changes before recording or discarding them.

## Worked explanation

Treat each command as an operation on a specific layer: working files, staging index, local history, or remote refs. The examples show how to inspect the current state, perform the requested action, and verify the outcome.

## Common mistakes

- Running the command from a different repository than intended.
- Confusing authentication with repository authorization.
- Skipping the inspection step before an operation that changes remote state.
- Reusing a sample URL without replacing the host, owner, and project.

## Exercises - solved

**Question:** Does changing a remote URL change local commits?

**Answer:** No. It only changes where Git fetches from or pushes to.

**Check:** Confirm the configured remote and current branch with **git remote -v** and **git status -sb**.

## Terminal coding challenge - solved

**Task:** Replace an old remote URL with the correct SSH URL and verify it.

**Solution:**

~~~sh
git remote set-url origin git@host.example:team/project.git
git remote -v
~~~

**Verification:** Inspect the command result and repository status. A remote operation should be confirmed with the matching remote-ref or tracking command.

## Remember

A remote is a destination, not a backup by itself. Confirm what is published, protect credentials, and coordinate changes to shared branches.

## References

- [git remote set-url](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories)
