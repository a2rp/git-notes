# Chapter 003 - Install Git and Verify the Setup

## Core idea

Install the command-line tool using the operating system package manager or installer, then verify both availability and version. Restart a terminal after changing PATH. GUI clients can use the same Git installation and repository.

## Command examples

~~~sh
git --version
where.exe git
git status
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

**Question:** What does “command not found” usually mean after installation?

**Answer:** The executable is missing from PATH or the terminal was not restarted.

**Check:** Run **git status** after the exercise and explain which repository layer changed.

## Coding challenge - solved

**Task:** Verify the installation and create a temporary repository.

**Solution:**

~~~sh
git --version
mkdir git-check
cd git-check
git init
git status
~~~

**Expected result:** The commands complete the task using Git's normal repository workflow. Confirm the result with status or history before continuing.

## Remember

Make changes deliberately, inspect them, and keep a clear commit history. Practice risky operations only in a disposable repository.

## References

- [Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
