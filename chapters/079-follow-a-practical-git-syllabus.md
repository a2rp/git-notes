# Chapter 079 - Follow a Practical Git Syllabus

## Course outcomes

By the end of this course, a learner should be able to:

- Create a repository, configure identity, stage selected changes, and make focused commits.
- Inspect history, compare changes, use tags, and understand branch pointers.
- Work with branches, merges, conflicts, rebases, and patches.
- Connect remotes, clone, fetch, pull, push, fork, and prepare review requests.
- Recover local work with reflog and choose safe undo methods.
- Configure ignore rules, attributes, large-file tracking, and signatures.
- Explain submodules, worktrees, hooks, and automated checks.
- Follow a hosted collaboration flow on multiple common Git hosting services.

## Syllabus modules

| Module | Chapters | Learning goal |
|---|---:|---|
| Foundations | 001–006 | Understand Git, install it, set identity, and track files |
| Staging and local history | 007–015 | Build commits and inspect changes and history |
| Branches and workflow | 016–021 | Branch, merge, and work safely with remotes and SSH |
| Remote collaboration | 022–036 | Track remote branches, publish work, clone, fork, review, and revert |
| Recovery and repository rules | 037–046 | Use reset, clean, amend, rebase, reflog, ignore, attributes, LFS, and signing |
| Advanced Git tools | 047–054 | Apply patches, bisect, resolve conflicts, automate, use hooks, submodules, worktrees, and advanced remotes |
| Hosted project workflows | 055–072 | Configure projects and collaborate through hosted branch and review tools |
| Assessment and practice | 073–080 | Review, practice, test understanding, and follow a study plan |

## Solved checkpoint questions

1. **What is the safest first action before a history-changing command?**  
   **Answer:** Inspect git status, review the diff, and make a rescue reference or backup if the work matters.

2. **Which should be practiced before hosted collaboration?**  
   **Answer:** Local staging, commits, branch creation, status, and diff.

3. **How can you verify course progress?**  
   **Answer:** Keep a learning log recording concepts practiced, commands run, and mistakes recovered from.

## Final syllabus challenge - solved

**Task:** Complete one end-to-end feature workflow.

**Solution:**

~~~sh
git switch main
git pull --ff-only
git switch -c feature/first-task
# edit and test project files
git status --short
git diff
git add path/to/changed-file
git diff --cached
git commit -m "Implement first task"
git push -u origin feature/first-task
git diff origin/main...HEAD
~~~

The result is a focused branch with a reviewable commit and a checked outgoing diff. The hosted review and merge happen after required checks and approval.

## References

- [Pro Git book](https://git-scm.com/book/en/v2)
