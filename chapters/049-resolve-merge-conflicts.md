# Chapter 049 - Resolve Merge Conflicts Deliberately

## Core idea

A conflict occurs when Git cannot combine edits automatically. Inspect the conflict markers and both versions, edit the file into the intended result, remove markers, run tests, stage the resolution, and continue or finish the merge. Abort returns to the pre-merge state.

## Command examples

~~~sh
git status
git diff --merge
git diff --check
git add conflicted-file
git merge --continue
git merge --abort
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

**Question:** What does staging a conflicted file communicate?

**Answer:** It marks that path as resolved with the exact merged contents currently in the file.

**Check:** Confirm the resulting commit, conflict state, or test result before proceeding.

## Terminal coding challenge - solved

**Task:** Resolve one file by keeping the intended lines from both sides, check for leftover markers, then complete the merge.

**Solution:**

~~~sh
git status
git diff --check
git add conflicted-file
git merge --continue
~~~

**Verification:** Run the relevant test or inspection command and confirm the repository is in the intended state.

## Remember

Automate repeatable checks, keep credentials private, and review every history-changing operation before publishing.

## References

- [Resolving merge conflicts](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
