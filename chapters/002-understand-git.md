# Chapter 002 - Understand Git and Version History

## Core idea

Git is a distributed version control system. Each clone contains project history, so local commits and inspection work offline. A commit records a tree snapshot and points to its parent; branch names move as new commits are created.

## Command examples

~~~sh
git status
git log --oneline --graph --decorate --all
git show HEAD
~~~

Read each command before running it. Use **git status** and **git diff** to inspect the effect; command output can vary with the repository state and operating system.

## Worked explanation

The commands above demonstrate the normal sequence for this topic. First inspect the current repository, then make the smallest change needed, then verify the result. Git commands operate on different layers: working files, staging area, local commit history, and remote refs. Knowing which layer changes helps prevent accidental data loss.

## Common mistakes

- Running a command in the wrong directory.
- Assuming an unstaged edit will be included in a commit.
- Copying a command without replacing sample paths or names.
- Treating local history and remote history as automatically synchronized.

## Exercises - solved

**Question:** What is the difference between a commit and a branch name?

**Answer:** A commit is a recorded snapshot; a branch is a movable reference to a commit.

**Check:** Run **git status** after the exercise and explain which repository layer changed.

## Coding challenge - solved

**Task:** Inspect a repository and summarize its latest three commits.

**Solution:**

~~~sh
git log -3 --oneline --decorate
~~~

**Expected result:** The commands complete the task using Git's normal repository workflow. Confirm the result with status or history before continuing.

## Remember

Make changes deliberately, inspect them, and keep a clear commit history. Practice risky operations only in a disposable repository.

## References

- [Git documentation](https://git-scm.com/doc)
