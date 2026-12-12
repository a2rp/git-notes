# Chapter 001 - Follow the Git Learning Roadmap

## The main idea

Git records versions of a project so you can inspect changes, return to earlier states, and collaborate without passing folders around. A repository stores its history locally. A remote is another copy, often hosted online, that can exchange commits with your local repository.

## Four places to understand

- **Working tree:** files you currently edit.
- **Staging area:** the selected changes for the next commit.
- **Local repository:** committed snapshots and their history.
- **Remote repository:** a named connection to another repository.

A commit points to a snapshot and its parent commit. Branches are movable names for commits. This makes branching lightweight: creating a branch does not copy the whole project.

## A normal local loop

~~~sh
git init
git status
git add README.md
git diff --cached
git commit -m "Add project overview"
git log --oneline
~~~

**git add** stages the file's current contents. If you edit it again, stage it again. A commit records only staged changes, not every modified file automatically.

## A normal collaboration loop

~~~sh
git remote -v
git fetch origin
git pull --ff-only
git push origin main
~~~

Fetch downloads remote history without merging it into your current branch. Pull fetches and integrates. Push publishes local commits. If the histories diverge, inspect them before choosing merge or rebase.

## A safe undo map

- Unstage a file while keeping edits: **git restore --staged path/to/file**
- Discard edits in a file: **git restore path/to/file**
- Create a new commit that reverses a published commit: **git revert COMMIT_ID**
- Move a local branch pointer: **git reset**; inspect the mode and consequences first.

Commands that discard changes can destroy work. Check **git status** and **git diff** before using them.

## Worked example

After editing notes, status shows one modified file. **git diff** reviews unstaged edits. **git add notes.md** moves the selected snapshot into staging. **git diff --cached** reviews exactly what the next commit will contain. A commit with a clear message records that snapshot locally. A later push sends it to the configured remote.

## Exercises - solved

1. Does **git add** create a commit?  
   **Answer:** No. It stages content. **git commit** records the staged snapshot.

2. Is a branch a separate copied project folder?  
   **Answer:** No. It is a movable name pointing to a commit.

3. Which command previews unstaged edits?  
   **Answer:** **git diff**. Use **git diff --cached** for staged edits.

## Terminal challenge - solved

**Task:** Start a repository, create a file, stage it, commit it, and inspect the new history.

**Solution:**

~~~sh
mkdir git-practice
cd git-practice
git init
printf "Practice repository\\n" > README.md
git status
git add README.md
git diff --cached
git commit -m "Create practice repository"
git log --oneline
~~~

The final log contains the new commit. The working tree should be clean.

## Key habit

Before every risky change, ask: which area will this command change, and can I inspect or recover the current state first?

## References

- [Pro Git book](https://git-scm.com/book/en/v2)
