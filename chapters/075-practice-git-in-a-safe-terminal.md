# Chapter 075 - Practice Git in a Safe Terminal

## A safe practice environment

Git commands are easiest to learn in a terminal and a disposable local directory. A text editor can create files; a shell runs commands; Git records the project. A programming-language compiler is not required to practice Git, but a project may use one in its tests.

~~~sh
mkdir git-sandbox
cd git-sandbox
git init
git status
printf "Sandbox notes\\n" > README.md
git add README.md
git diff --cached
git commit -m "Create sandbox notes"
git log --oneline
~~~

On Windows PowerShell, use a native file command such as Set-Content rather than relying on shell-specific printf syntax. Git commands remain the same when Git is installed and available on PATH.

## Use an editor and inspect changes

Create a file in an editor, save it, then run git status and git diff. Stage only the intended file and inspect git diff --cached. After committing, use git show to review the snapshot.

~~~sh
git status --short
git diff -- README.md
git add README.md
git diff --cached -- README.md
git commit -m "Update sandbox instructions"
git show --stat HEAD
~~~

## Exercises - solved

1. **Do you need a compiler to learn staging and commits?**  
   **Answer:** No. Git operates on files of any type.

2. **Why use a sandbox folder?**  
   **Answer:** It prevents practice commands from changing important work.

3. **How can you confirm Git is installed?**  
   **Answer:** Run git --version.

## Terminal challenge - solved

**Task:** Create a two-file project, commit only one file, then stage the second file in a separate commit.

**Solution:**

~~~sh
mkdir two-step
cd two-step
git init
printf "One\\n" > first.txt
printf "Two\\n" > second.txt
git add first.txt
git diff --cached
git commit -m "Add first file"
git status --short
git add second.txt
git commit -m "Add second file"
git log --oneline -2
~~~

The first commit contains first.txt only; the second adds second.txt. In PowerShell, create the files with Set-Content and use the same Git commands.

## References

- [Git tutorial](https://git-scm.com/docs/gittutorial)
