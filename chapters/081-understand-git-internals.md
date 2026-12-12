# Chapter 081 - Understand Git's Internal Data Model

Git stores snapshots and names that point to them. Knowing the basic model makes commands such as commit, branch, and checkout easier to reason about.

## The four pieces

- **Working tree:** the files you currently edit.
- **Index:** the proposed snapshot prepared by `git add`.
- **Commit:** a saved snapshot plus parent commit(s), author information, time, and message.
- **References:** readable names such as branches and tags that point to commits. `HEAD` says which branch or commit is currently checked out.

A commit does not store a list of file edits as its main identity. It points to a tree representing the snapshot. Git reuses identical content, so unchanged files need not be stored again in every snapshot.

## Objects and object IDs

Git's object database has four common object kinds:

- **Blob:** file contents, without the filename.
- **Tree:** names, modes, and object IDs for files and subdirectories.
- **Commit:** a root tree, parent commit IDs, and metadata.
- **Tag object:** metadata for an annotated tag and the object it names.

Object IDs are content-derived identifiers. If content changes, the resulting object ID changes. Do not treat an object ID as a secret or as an encrypted copy of the content.

## Inspect the model safely

~~~sh
git status --short
git ls-files --stage
git cat-file -t HEAD
git cat-file -p HEAD
git cat-file -p HEAD^{tree}
git show-ref --heads --tags
git symbolic-ref HEAD
~~~

`git cat-file` reads stored objects. `git ls-files --stage` shows index entries. These are inspection commands; they do not rewrite project history.

To see where the current branch points:

~~~sh
git branch --show-current
git rev-parse HEAD
git log --oneline --decorate -5
~~~

A branch name is a movable reference. When you commit on that branch, Git advances the branch reference to the new commit. A detached `HEAD` points directly to a commit until you switch to or create a branch.

## Why the index matters

Suppose `README.md` has one staged edit and one later unstaged edit. The next commit includes the staged version only. Compare both areas with:

~~~sh
git diff -- README.md
git diff --cached -- README.md
~~~

This is why checking the staged diff before committing is useful: the index is the exact proposed snapshot.

## Exercises - solved

1. **Name the place where `git add` puts the next snapshot's content.**  
   **Solution:** The index, also called the staging area.
2. **Which object records a directory's entries?**  
   **Solution:** A tree object records names, modes, and references to blobs or child trees.
3. **Does a branch contain all project files?**  
   **Solution:** No. It is a reference that points to a commit; that commit points to a tree snapshot.

## Coding challenge - solved

**Challenge:** Inspect the current branch name, commit ID, and the object kind at `HEAD` without changing anything.

**Solution:**

~~~sh
git branch --show-current
git rev-parse HEAD
git cat-file -t HEAD
~~~

The output reports the branch, commit identifier, and `commit`. The commands only inspect repository metadata.

## References

- [Git internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)
