# Chapter 047 - Apply a Commit or Patch Selectively

## Core idea

Cherry-pick replays the change from an existing commit onto the current branch and creates a new commit. It is useful for moving a focused fix between branches. A patch file can carry a diff for review or transfer; inspect it before applying.

## Command examples

~~~sh
git show COMMIT_ID
git cherry-pick COMMIT_ID
git cherry-pick --abort
git format-patch -1 COMMIT_ID
~~~

The exact output depends on repository state and installed tooling. Inspect the change before applying it, and run the same checks locally that the shared workflow expects.

## Worked explanation

First identify the target commit, branch, or file. Apply only the intended change, resolve any conflict explicitly, then inspect the result and run tests. Automation should fail clearly when a required check does not pass.

## Common mistakes

- Applying a patch or commit without confirming the destination branch.
- Marking a conflict resolved before removing all markers.
- Treating local hooks as enforcement that cannot be bypassed.
- Giving automated jobs broader permissions or secrets than they need.

## Exercises - solved

**Question:** Does cherry-pick preserve the original commit ID?

**Answer:** No. It applies the change as a new commit with a different parent and therefore a new ID.

**Check:** Confirm the resulting commit, conflict state, or test result before proceeding.

## Terminal coding challenge - solved

**Task:** Apply one isolated fix commit to a release branch and inspect the result.

**Solution:**

~~~sh
git switch release/1.x
git cherry-pick COMMIT_ID
git show --stat HEAD
~~~

**Verification:** Run the relevant test or inspection command and confirm the repository is in the intended state.

## Remember

Automate repeatable checks, keep credentials private, and review every history-changing operation before publishing.

## References

- [git cherry-pick](https://git-scm.com/docs/git-cherry-pick)
