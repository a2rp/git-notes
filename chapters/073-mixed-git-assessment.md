# Chapter 073 - Review Git with a Solved Assessment

## Instructions

Try each item before reading its answer. Work in a disposable repository. This is a mixed assessment of local history, branches, remotes, recovery, and collaboration.

## Questions - solved

1. **A file is modified but not staged. What will an ordinary commit include?**  
   **Answer:** It will not include that edit. Stage it with git add, then inspect git diff --cached.

2. **Unstage a file but keep its working edits.**  
   **Answer:** Run git restore --staged path/to/file.

3. **Create and switch to a new feature branch.**  
   **Answer:** Run git switch -c feature/summary.

4. **Why can a push be rejected as non-fast-forward?**  
   **Answer:** The remote branch has commits missing from the local branch. Fetch and inspect before integrating.

5. **How do you undo a published commit without rewriting shared history?**  
   **Answer:** Use git revert COMMIT_ID and publish the new inverse commit.

6. **How do you preview untracked files that clean would delete?**  
   **Answer:** Use git clean -nd; add -x only if you intentionally want to include ignored files in the preview.

7. **How can you find a branch tip moved by a mistaken reset?**  
   **Answer:** Inspect git reflog, then create a rescue branch at the desired reflog entry.

8. **What is required before a feature branch can be reviewed remotely?**  
   **Answer:** Push it, compare its diff with the target branch, and create the review request with a clear description.

9. **What should be done if an access token was committed?**  
   **Answer:** Revoke or rotate it immediately. Removing it from the latest file does not erase it from history.

10. **What is the purpose of a tag?**  
    **Answer:** Give a stable name to a specific commit, often a release point.

## Solved challenge

**Task:** Create a feature branch, stage one file, inspect and commit it, publish the branch, then inspect the remote tracking state.

**Solution:**

~~~sh
git status -sb
git switch -c feature/summary
git add README.md
git diff --cached
git commit -m "Improve project summary"
git push -u origin feature/summary
git branch -vv
git log --oneline --decorate -5
~~~

**Expected result:** The feature branch tracks origin/feature/summary, the commit appears in the log, and the staged change is recorded.

## References

- [Pro Git book](https://git-scm.com/book/en/v2)
