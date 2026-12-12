# Chapter 004 - Configure Your Commit Identity

## Core idea

Git stores author and committer names and email addresses in commits. Global settings apply to all repositories for the user; local settings override them in the current repository. These values describe commit metadata and are not authentication credentials.

## Command examples

~~~sh
git config --global user.name "Ashish Ranjan"
git config --global user.email "you@example.com"
git config --show-origin --get-regexp user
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

**Question:** How can one repository use a different email from the global value?

**Answer:** Set user.email with git config --local inside that repository.

**Check:** Run **git status** after the exercise and explain which repository layer changed.

## Coding challenge - solved

**Task:** Set a repository-specific name and confirm its source.

**Solution:**

~~~sh
git config --local user.name "Project Author"
git config --show-origin --get user.name
~~~

**Expected result:** The commands complete the task using Git's normal repository workflow. Confirm the result with status or history before continuing.

## Remember

Make changes deliberately, inspect them, and keep a clear commit history. Practice risky operations only in a disposable repository.

## References

- [Git configuration](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
