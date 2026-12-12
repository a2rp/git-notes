# Chapter 015 - Find Help for Git Commands

## Core idea

Git help is available in terminal manuals and concise command usage. Read the exact installed version documentation when options vary. Use help to understand flags before running destructive commands.

## Command examples

~~~sh
git help
git help reset
git reset -h
git help -a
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

**Question:** How can you inspect reset options without changing repository state?

**Answer:** Use git reset -h or open git help reset; these display help rather than performing a reset.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Open concise help for a command and identify its safe preview or inspection option.

**Solution:**

~~~sh
git clean -h
git status
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [Git documentation](https://git-scm.com/docs)
