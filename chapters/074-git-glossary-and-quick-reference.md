# Chapter 074 - Learn the Git Glossary and Quick Reference

## Core vocabulary

- **Repository:** Project files plus Git metadata and history.
- **Working tree:** Current checked-out files.
- **Index or staging area:** Proposed content for the next commit.
- **Commit:** A snapshot with metadata and parent references.
- **Branch:** A movable name pointing to a commit.
- **HEAD:** The current checkout reference, usually attached to a branch.
- **Remote:** A named URL for another repository.
- **Origin:** A conventional name for the primary remote.
- **Upstream:** The remote branch a local branch tracks.
- **Remote-tracking branch:** A local record of the last fetched remote branch.
- **Fetch:** Download remote objects and update remote-tracking refs.
- **Pull:** Fetch and integrate into the current branch.
- **Push:** Publish local commits to a remote.
- **Merge:** Combine histories, sometimes with a merge commit.
- **Rebase:** Replay commits onto a different base, changing their IDs.
- **Conflict:** A change Git cannot combine automatically.
- **Tag:** A name attached to a particular commit.
- **Stash:** A local shelf for uncommitted changes.
- **Reflog:** Local record of recent reference movements.
- **Cherry-pick:** Apply one commit change onto the current branch.
- **Revert:** Add a commit that inverses an earlier change.
- **Reset:** Move a branch and optionally update the index or files.
- **Ignore rule:** Pattern preventing untracked paths from appearing in normal status.
- **Submodule:** Nested repository pinned to a particular commit.
- **Worktree:** A second checked-out directory sharing repository objects.
- **Fast-forward:** Move a branch pointer forward without creating a merge commit.
- **Non-fast-forward:** Update rejected because it would omit remote history.
- **Bare repository:** Repository storage without a checked-out working tree.
- **Hook:** Program invoked at a Git lifecycle event.
- **Patch:** Text representation of a set of changes.

## Examples

~~~sh
git status -sb
git log --graph --oneline --all
git remote -v
git diff --cached
git reflog
~~~

## Exercises - solved

1. **What is the index?**  
   **Answer:** The staging area that holds the next commit snapshot.

2. **What does fetch do that pull does not?**  
   **Answer:** Fetch downloads and records remote history but does not integrate it into the current branch.

3. **Which operation usually preserves shared history when undoing a published change?**  
   **Answer:** Revert.

4. **Is a stash a remote backup?**  
   **Answer:** No. It is local repository data and may not exist in another clone.

## Solved challenge

**Task:** Explain the state after a file is edited, staged, edited again, and committed without staging the second edit.

**Answer:** The commit contains the staged version from before the second edit. The later edit remains in the working tree. Check with git status and compare git diff with git diff --cached.

## References

- [Git glossary](https://git-scm.com/docs/gitglossary)
