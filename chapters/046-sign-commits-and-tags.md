# Chapter 046 - Sign and Verify Commits

## Core idea

Cryptographic signatures help verify that a commit or tag was signed by a key you trust. Configure a signing format and key, sign new commits, and verify signatures with the corresponding verification tools. Signing does not encrypt file contents and does not prove code quality.

## Command examples

~~~sh
git config --global gpg.format ssh
git config --global user.signingkey 
/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git log --show-signature -1
~~~

The exact output depends on repository state and installed tools. Verify each path and configured setting before applying rules to a shared project.

## Worked explanation

Use the inspection command first to see which rule applies. Then make the smallest repository change, review the staged diff, and confirm that collaborators can reproduce the behavior from versioned configuration.

## Common mistakes

- Assuming ignore rules untrack files that were already committed.
- Rewriting line endings without checking the resulting diff.
- Committing private keys, local secrets, or generated binary data.
- Assuming a signature or file pointer contains or validates the full underlying content.

## Exercises - solved

**Question:** Does a valid signature mean the change is safe or correct?

**Answer:** No. It links a commit to a signing key; review and tests are still needed.

**Check:** Inspect the relevant index, attribute, or signature state with the commands shown before committing.

## Terminal coding challenge - solved

**Task:** Configure SSH signing for future commits and inspect a signed commit after creation.

**Solution:**

~~~sh
git config --global gpg.format ssh
git config --global user.signingkey 
/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git log --show-signature -1
~~~

**Verification:** Review the generated configuration and run the verification command. Keep credentials and private signing material outside the repository.

## Remember

Repository configuration is shared with collaborators. Make its effect explicit and check the diff before publishing it.

## References

- [Signing commits](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)
