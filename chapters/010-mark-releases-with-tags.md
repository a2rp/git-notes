# Chapter 010 - Mark Releases with Tags

## Core idea

Tags name specific commits, often release points. Lightweight tags are simple references; annotated tags include a message, tagger, and date. Tags do not move with branch advancement, so create them on the intended commit and push them explicitly.

## Command examples

~~~sh
git tag
git tag v1.0.0
git tag -a v1.0.0 -m "First release"
git show v1.0.0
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

**Question:** What is the main difference between an annotated tag and a lightweight tag?

**Answer:** An annotated tag is a separate metadata object with a message and tagger information; a lightweight tag is just a reference to a commit.

**Check:** Explain which files or history references changed, then confirm with **git status**.

## Terminal coding challenge - solved

**Task:** Create an annotated release tag for the current commit, inspect it, then publish that tag.

**Solution:**

~~~sh
git tag -a v1.0.0 -m "First release"
git show v1.0.0
git push origin v1.0.0
~~~

**Verification:** Inspect the command result and repository status. If the operation affects history, confirm the intended commit or tag with **git log** or **git show**.

## Remember

Keep the change focused, use descriptive messages, and practice recovery commands in a disposable repository first.

## References

- [Git tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
