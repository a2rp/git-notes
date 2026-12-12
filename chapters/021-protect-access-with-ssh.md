# Chapter 021 - Secure Git Access with SSH Keys

## Core idea

SSH keys authenticate without entering an account password for every Git operation. Keep the private key on your device and add only the public key to the hosting account. Use a passphrase and an agent where possible; never paste a private key into a website or repository.

## Command examples

~~~sh
ssh-keygen -t ed25519 -C "you@example.com"
ssh-add 
/.ssh/id_ed25519
ssh -T git@host.example
ssh-keygen -lf 
/.ssh/id_ed25519.pub
~~~

The exact output depends on repository state. Use **git status** to see the current state and **git diff** to inspect content changes before recording or discarding them.

## Worked explanation

Treat each command as an operation on a specific layer: working files, staging index, local history, or remote refs. The examples show how to inspect the current state, perform the requested action, and verify the outcome.

## Common mistakes

- Running the command from a different repository than intended.
- Confusing staged and unstaged changes.
- Skipping the inspection step before an operation that changes history or files.
- Reusing sample names without checking whether the path exists.

## Exercises - solved

**Question:** Which part of an SSH key pair can be shared with a hosting service?

**Answer:** The public key ending in .pub. The private key must remain secret.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Generate a dedicated key pair, load the private key into an agent, and verify its fingerprint.

**Solution:**

~~~sh
ssh-keygen -t ed25519 -C "work-device"
ssh-add 
/.ssh/id_ed25519
ssh-keygen -lf 
/.ssh/id_ed25519.pub
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [GitHub SSH authentication](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
