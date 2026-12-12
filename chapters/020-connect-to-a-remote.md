# Chapter 020 - Connect a Local Repository to a Remote

## Core idea

A remote is a named URL for another repository. origin is a common name, not a special keyword. Add the connection, check it, then set upstream on the first push. Avoid initializing unrelated histories unless you intentionally plan to reconcile them.

## Command examples

~~~sh
git remote add origin https://host/account/project.git
git remote -v
git branch -M main
git push -u origin main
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

**Question:** What does -u set on the first push?

**Answer:** It records the upstream tracking branch so later pull and push commands can infer the remote branch.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Connect a local main branch to a new remote and publish it.

**Solution:**

~~~sh
git remote add origin https://host/account/project.git
git branch -M main
git push -u origin main
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [Working with remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
