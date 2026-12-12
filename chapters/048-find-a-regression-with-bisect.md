# Chapter 048 - Find a Regression with Bisect

## Core idea

Bisect performs a binary search through commit history to find the change that introduced a behavior. Mark known-good and known-bad commits, test the selected midpoint, then mark it. Use a repeatable test; skip commits that cannot be tested.

## Command examples

~~~sh
git bisect start
git bisect bad
git bisect good GOOD_COMMIT
git bisect run ./test-regression.sh
git bisect reset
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

**Question:** Why does bisect need known good and known bad points?

**Answer:** They establish an interval containing the regression so Git can repeatedly narrow it.

**Check:** Confirm the resulting commit, conflict state, or test result before proceeding.

## Terminal coding challenge - solved

**Task:** Automate a reproducible regression test across commits and clean up the bisect session afterward.

**Solution:**

~~~sh
git bisect start
git bisect bad
git bisect good GOOD_COMMIT
git bisect run ./test-regression.sh
git bisect reset
~~~

**Verification:** Run the relevant test or inspection command and confirm the repository is in the intended state.

## Remember

Automate repeatable checks, keep credentials private, and review every history-changing operation before publishing.

## References

- [git bisect](https://git-scm.com/docs/git-bisect)
