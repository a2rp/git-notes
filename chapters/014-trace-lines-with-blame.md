# Chapter 014 - Trace Line History with Blame

## Core idea

Blame annotates each current line with the commit and author that last changed it. It is a navigation aid, not proof of fault or intent. Follow the referenced commit with git show to understand the wider change and context.

## Command examples

~~~sh
git blame README.md
git blame -L 10,25 README.md
git show COMMIT_ID -- README.md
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

**Question:** Does blame identify who is responsible for a bug?

**Answer:** Not by itself. It shows the last commit that changed each line; intent and causality require reviewing surrounding history.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Find who last changed lines 10 through 20 of a file and inspect that commit.

**Solution:**

~~~sh
git blame -L 10,20 README.md
git show COMMIT_ID -- README.md
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [git blame](https://git-scm.com/docs/git-blame)
