# Chapter 065 - Add SSH Authentication for GitLab

## Core idea

Generate an SSH key pair, protect the private key, and register only the public key with the account. Load the key into an agent and test the expected identity. If several keys exist, configure a host alias so Git selects the intended identity.

## Command examples

~~~sh
ssh-keygen -t ed25519 -C "gitlab-workstation"
ssh-add 
/.ssh/id_ed25519
ssh -T git@gitlab.example
ssh-keygen -lf 
/.ssh/id_ed25519.pub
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

**Question:** Why might a machine with several keys need an SSH host alias?

**Answer:** It lets the SSH configuration select a specific key for a named host connection.

**Check:** Verify the remote and upstream with **git remote -v** and **git status -sb**.

## Terminal coding challenge - solved

**Task:** Create an SSH identity, load it, and verify the public fingerprint without exposing the private key.

**Solution:**

~~~sh
ssh-keygen -t ed25519 -C "gitlab-workstation"
ssh-add 
/.ssh/id_ed25519
ssh-keygen -lf 
/.ssh/id_ed25519.pub
~~~

**Verification:** Inspect the branch, destination URL, and outgoing commits before creating a review or pushing.

## Remember

Use the hosting project for access control and collaboration, but keep a reviewable local Git history for every change.

## References

- [GitLab SSH keys](https://docs.gitlab.com/user/ssh/)
