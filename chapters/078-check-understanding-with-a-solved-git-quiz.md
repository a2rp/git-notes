# Chapter 078 - Check Understanding with a Solved Git Quiz

## Quiz - questions with answers

Choose one answer, then compare with the explanation.

1. **What does git add do?**  
   A. Pushes to a remote. B. Stages current file content. C. Creates a tag.  
   **Answer: B.** It updates the index for the next commit.

2. **Which command shows unstaged edits?**  
   A. git diff. B. git fetch. C. git tag.  
   **Answer: A.** git diff compares the working tree with the index.

3. **What does git fetch do?**  
   A. Deletes a remote branch. B. Downloads remote history without integrating it. C. Commits staged files.  
   **Answer: B.** Integration is a separate decision.

4. **What is a branch?**  
   A. A copy of the entire project. B. A movable name for a commit. C. A patch file.  
   **Answer: B.** Branches are lightweight references.

5. **Which operation normally undoes a published commit safely?**  
   A. git revert. B. git clean. C. git reset --hard.  
   **Answer: A.** Revert adds a new inverse commit.

6. **What does git stash push -u include?**  
   A. Untracked files as well as tracked edits. B. Only tags. C. Remote commits.  
   **Answer: A.** The -u option includes untracked paths.

7. **Can .gitignore untrack a committed file?**  
   A. Yes, immediately. B. No. C. Only after a push.  
   **Answer: B.** Ignore rules affect untracked paths; remove a tracked path from the index separately if desired.

8. **What is the usual result of git push -u origin feature/x?**  
   A. It sets upstream tracking and publishes the branch. B. It deletes origin. C. It rebases main.  
   **Answer: A.** Later push and pull can infer the tracking branch.

9. **What does a reflog record?**  
   A. Remote server logs. B. Recent local reference movements. C. File contents.  
   **Answer: B.** It can help find previous local branch positions.

10. **What should precede git clean -fd?**  
    A. A dry run with git clean -nd. B. A forced push. C. A new tag.  
    **Answer: A.** Review the exact untracked paths before deletion.

11. **Why can rebase change commit IDs?**  
    A. It changes the parent relationship when replaying commits. B. It changes file permissions only. C. It creates a tag.  
    **Answer: A.** Commit identity includes its parent and tree.

12. **What does a tag usually mark?**  
    A. A specific commit, often a release. B. The current index. C. An ignored file.  
    **Answer: A.** Tags point to a chosen historical commit.

## Score guide

- 10–12 correct: practice collaboration and recovery scenarios.
- 7–9 correct: review staging, remotes, and safe undo.
- 0–6 correct: repeat the foundational chapters and run each command in a sandbox.

## Solved challenge

**Task:** Explain why git push can fail after a teammate publishes a commit.

**Answer:** Local and remote histories diverged. Fetch, inspect both sides, integrate the teammate commit with an appropriate merge or rebase, test, then push. Do not overwrite the remote by force unless explicitly coordinated.

## References

- [Git documentation](https://git-scm.com/docs)
