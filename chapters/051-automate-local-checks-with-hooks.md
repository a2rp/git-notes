# Chapter 051 - Automate Local Checks with Hooks

## Core idea

A hook is a program Git runs at a lifecycle point, such as before a commit. Hooks can format files or run quick tests locally. They are not a security boundary because local hooks can be bypassed; enforce required checks on a trusted server or pipeline too.

## Command examples

~~~sh
git config core.hooksPath .githooks
mkdir -p .githooks
printf "#!/bin/sh\\ngit diff --cached --check\\n" > .githooks/pre-commit
chmod +x .githooks/pre-commit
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

**Question:** Can a local pre-commit hook guarantee that every pushed change passed tests?

**Answer:** No. A contributor can bypass or remove local hooks; enforce required checks in shared server-side policy or automation.

**Check:** Confirm the resulting commit, conflict state, or test result before proceeding.

## Terminal coding challenge - solved

**Task:** Add a pre-commit hook that rejects whitespace errors in staged changes.

**Solution:**

~~~sh
mkdir -p .githooks
printf "#!/bin/sh\\nexec git diff --cached --check\\n" > .githooks/pre-commit
chmod +x .githooks/pre-commit
git config core.hooksPath .githooks
~~~

**Verification:** Run the relevant test or inspection command and confirm the repository is in the intended state.

## Remember

Automate repeatable checks, keep credentials private, and review every history-changing operation before publishing.

## References

- [Git hooks](https://git-scm.com/docs/githooks)
