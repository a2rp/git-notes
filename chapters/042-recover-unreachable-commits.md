# Chapter 042 - Recover Commits and Lost Work

## Core idea

If a branch was moved or deleted, inspect the reflog first and create a rescue branch at the desired commit. If no reference remains, git fsck may reveal dangling objects. Recovery chances decrease after garbage collection, so act promptly and avoid cleanup until important objects are rescued.

## Command examples

~~~sh
git reflog --all
git branch rescue/recovered COMMIT_ID
git fsck --no-reflogs --unreachable
git show COMMIT_ID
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

**Question:** What should you do after locating a valuable dangling commit?

**Answer:** Create a branch or tag pointing to it immediately, then inspect and restore the needed files.

**Check:** Inspect the relevant index, attribute, or signature state with the commands shown before committing.

## Terminal coding challenge - solved

**Task:** Locate a known prior commit in the reflog and anchor it with a rescue branch.

**Solution:**

~~~sh
git reflog
git branch rescue/work HEAD@{2}
git log --oneline rescue/work -3
~~~

**Verification:** Review the generated configuration and run the verification command. Keep credentials and private signing material outside the repository.

## Remember

Repository configuration is shared with collaborators. Make its effect explicit and check the diff before publishing it.

## References

- [git fsck](https://git-scm.com/docs/git-fsck)
