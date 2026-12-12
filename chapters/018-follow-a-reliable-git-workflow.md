# Chapter 018 - Follow a Reliable Git Workflow

## Core idea

A safe workflow keeps changes small, branches focused, and history reviewable. Start from an up-to-date base, implement one task, inspect and test, commit with purpose, then integrate and publish. Coordinate shared branches rather than force-pushing over teammates.

## Command examples

~~~sh
git switch main
git pull --ff-only
git switch -c feature/profile
git status --short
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

**Question:** Why update the base before creating a feature branch?

**Answer:** It reduces avoidable conflicts and makes the feature start from the latest shared commit.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Start a feature from updated main, make a change, commit it, and publish the branch.

**Solution:**

~~~sh
git switch main
git pull --ff-only
git switch -c feature/profile
git add .
git commit -m "Add profile summary"
git push -u origin feature/profile
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [Pro Git: branching workflows](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows)
