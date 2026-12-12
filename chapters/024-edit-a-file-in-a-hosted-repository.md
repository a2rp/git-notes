# Chapter 024 - Edit Project Files in a Hosted Editor

## Core idea

A hosted editor can make a small change without a local clone. The change still becomes a commit on a branch. Direct commits to a protected main branch may be blocked; a feature branch and review request are safer for shared projects.

## Command examples

~~~sh
git clone https://host.example/team/project.git
git switch -c docs/fix-typo
git add README.md
git commit -m "Fix setup wording"
~~~

The exact output depends on repository state. Use **git status** to see the current state and **git diff** to inspect content changes before recording or discarding them.

## Worked explanation

Treat each command as an operation on a specific layer: working files, staging index, local history, or remote refs. The examples show how to inspect the current state, perform the requested action, and verify the outcome.

## Common mistakes

- Running the command from a different repository than intended.
- Confusing authentication with repository authorization.
- Skipping the inspection step before an operation that changes remote state.
- Reusing a sample URL without replacing the host, owner, and project.

## Exercises - solved

**Question:** When should a hosted editor change be proposed through a review rather than committed directly to main?

**Answer:** When the main branch is protected, the change needs review, or it affects shared production code.

**Check:** Confirm the configured remote and current branch with **git remote -v** and **git status -sb**.

## Terminal coding challenge - solved

**Task:** Create a focused documentation branch, commit one edit, and prepare it for review.

**Solution:**

~~~sh
git switch -c docs/fix-typo
git add README.md
git commit -m "Fix setup wording"
git push -u origin docs/fix-typo
~~~

**Verification:** Inspect the command result and repository status. A remote operation should be confirmed with the matching remote-ref or tracking command.

## Remember

A remote is a destination, not a backup by itself. Confirm what is published, protect credentials, and coordinate changes to shared branches.

## References

- [Editing files in GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)
