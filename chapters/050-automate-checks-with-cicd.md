# Chapter 050 - Automate Checks and Delivery

## Core idea

Continuous integration runs repeatable checks when changes are pushed or proposed. Continuous delivery can prepare a release; continuous deployment can publish automatically after conditions pass. Keep workflows fast, use least-privilege credentials, pin trusted actions or tools where practical, and never print secrets.

## Command examples

~~~sh
git status --short
git diff --check
npm test
git log -1 --oneline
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

**Question:** What is a useful first automated pipeline for a small project?

**Answer:** Check out the code, install dependencies reproducibly, run tests and lint, and report failure before any deployment step.

**Check:** Confirm the resulting commit, conflict state, or test result before proceeding.

## Terminal coding challenge - solved

**Task:** Define a pipeline with a test step that must pass before a release job can run.

**Solution:**

~~~sh
name: checks
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test
~~~

**Verification:** Run the relevant test or inspection command and confirm the repository is in the intended state.

## Remember

Automate repeatable checks, keep credentials private, and review every history-changing operation before publishing.

## References

- [GitHub Actions](https://docs.github.com/en/actions)
