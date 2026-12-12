# Chapter 005 - Start a Repository and Connect the Basic Workflow

## Core idea

Initialize an empty repository with git init or copy an existing remote repository with git clone. Check status before changing files. New repositories begin with no commits until something is staged and committed.

## Command examples

~~~sh
git init
git status
git log --oneline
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

**Question:** Does git init create the first commit?

**Answer:** No. It creates repository metadata; a commit requires staged content.

**Check:** Run **git status** after the exercise and explain which repository layer changed.

## Coding challenge - solved

**Task:** Initialize a clean practice folder and check its branch and status.

**Solution:**

~~~sh
mkdir first-repo
cd first-repo
git init
git status
~~~

**Expected result:** The commands complete the task using Git's normal repository workflow. Confirm the result with status or history before continuing.

## Remember

Make changes deliberately, inspect them, and keep a clear commit history. Practice risky operations only in a disposable repository.

## References

- [git init](https://git-scm.com/docs/git-init)
