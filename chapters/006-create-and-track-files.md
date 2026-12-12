# Chapter 006 - Create Files and Start Tracking Them

## Core idea

Git notices untracked files but does not include them in commits until they are staged. Stage a path explicitly when possible. git add records the file contents at the moment it runs; later edits must be staged again.

## Command examples

~~~sh
git status --short
git add README.md
git diff --cached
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

**Question:** Why can a changed file still be absent from the next commit?

**Answer:** It may not have been staged after the latest edit.

**Check:** Run **git status** after the exercise and explain which repository layer changed.

## Coding challenge - solved

**Task:** Create a note, inspect it as untracked, then stage and review it.

**Solution:**

~~~sh
printf "First note\\n" > notes.txt
git status --short
git add notes.txt
git diff --cached
~~~

**Expected result:** The commands complete the task using Git's normal repository workflow. Confirm the result with status or history before continuing.

## Remember

Make changes deliberately, inspect them, and keep a clear commit history. Practice risky operations only in a disposable repository.

## References

- [git add](https://git-scm.com/docs/git-add)
