# Chapter 022 - Add an SSH Remote

## Core idea

SSH remotes use a user-and-host URL and authenticate through a key pair. Add the URL under a remote name, verify the spelling, and test authentication separately. Authentication succeeding does not guarantee permission to a particular repository.

## Command examples

~~~sh
git remote add origin git@host.example:team/project.git
git remote -v
ssh -T git@host.example
git ls-remote origin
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

**Question:** Why can SSH authentication succeed while a push is rejected?

**Answer:** The key may identify an account that lacks write permission, or the remote path may point to a different project.

**Check:** Confirm the configured remote and current branch with **git remote -v** and **git status -sb**.

## Terminal coding challenge - solved

**Task:** Add an SSH remote, verify its URL, and list remote refs.

**Solution:**

~~~sh
git remote add origin git@host.example:team/project.git
git remote -v
git ls-remote origin
~~~

**Verification:** Inspect the command result and repository status. A remote operation should be confirmed with the matching remote-ref or tracking command.

## Remember

A remote is a destination, not a backup by itself. Confirm what is published, protect credentials, and coordinate changes to shared branches.

## References

- [Managing remote repositories](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories)
