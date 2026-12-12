# Chapter 056 - Add an SSH Key for Hosted Access

## Core idea

For SSH access, generate a key pair locally, protect the private key with a passphrase, and register only the public key with the hosting account. Load the private key into an agent and test the account identity. Use a separate key for work and personal contexts when useful.

## Command examples

~~~sh
ssh-keygen -t ed25519 -C "git-notes-device"
ssh-add 
/.ssh/id_ed25519
ssh -T git@host.example
ssh-keygen -lf 
/.ssh/id_ed25519.pub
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

**Question:** Which key file is safe to register with the hosting account?

**Answer:** The public key file ending in .pub. Keep the private key secret and local.

**Check:** Verify the repository metadata with **git status**, **git remote -v**, or the submodule/worktree inspection command.

## Terminal coding challenge - solved

**Task:** Create and load an SSH identity, then inspect the public-key fingerprint.

**Solution:**

~~~sh
ssh-keygen -t ed25519 -C "git-notes-device"
ssh-add 
/.ssh/id_ed25519
ssh-keygen -lf 
/.ssh/id_ed25519.pub
~~~

**Verification:** Inspect the resulting repository state and confirm that no secret material or unintended destination was added.

## Remember

A hosted service stores and coordinates Git objects; your local repository still controls its own working tree, commits, and configuration.

## References

- [GitHub SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
