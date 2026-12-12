# Chapter 083 - Choose the Right Merge and Resolve Conflicts

A merge combines histories. Before choosing a strategy, understand the branch shape and inspect what each side changed.

## Inspect before merging

~~~sh
git status --short --branch
git log --oneline --graph --decorate --all -15
git merge-base main feature/report
git diff main...feature/report
~~~

`git merge-base` finds the best common ancestor. The three-dot diff shows what the feature branch changed since it diverged from `main`. Confirm the working tree is clean before integrating branches.

## Common integration choices

- **Fast-forward:** moves the current branch pointer when it has no unique commits. Use `git merge --ff-only feature/report` to permit only this simple case.
- **Merge commit:** records both parent lines when histories diverged. Use `git merge --no-ff feature/report` when the team wants an explicit merge point.
- **Squash merge:** combines the source changes into one staged result without recording the source branch as a parent. Review and commit the result yourself with `git merge --squash feature/report`.
- **Rebase:** replays private commits on a new base and rewrites their IDs. Avoid rebasing commits that others already rely on unless the team has coordinated it.

A squash merge is not the same as a normal merge: the source branch's individual commits are not ancestors of the destination branch.

## Resolve a conflict

When a merge stops with conflicts:

~~~sh
git status
git diff --name-only --diff-filter=U
~~~

Open each listed file. Conflict markers separate the competing text. Edit the file into the intended final form, remove all markers, then stage the resolved file:

~~~sh
git add src/report.txt
git diff --check
git diff --cached
git merge --continue
~~~

If the result is wrong and you want to return to the state before this merge, use `git merge --abort` while the merge is still in progress. Do not run reset or clean as a substitute for understanding the current state.

## Useful conflict tools

~~~sh
git mergetool
git log --merge --oneline
git diff --ours -- path/to/file
git diff --theirs -- path/to/file
~~~

`ours` means the current checked-out side; `theirs` means the incoming side. During a rebase, the labels can feel reversed because the replayed commit is applied onto the checked-out base. Inspect the actual file and status before choosing either version.

`git rerere` can remember how you resolved a repeated conflict:

~~~sh
git config --local rerere.enabled true
git rerere status
~~~

It helps with recurring conflicts but does not replace review of the resulting file.

## Exercises - solved

1. **Require a simple fast-forward and fail otherwise.**  
   **Solution:** `git merge --ff-only feature/report`.
2. **A merge has conflicts. What is the safe order?**  
   **Solution:** Check status, inspect each conflicted file, edit the intended result, run `git diff --check`, stage resolved files, review the staged diff, and continue the merge.
3. **You accidentally selected the incoming side for a conflict.**  
   **Solution:** Before continuing, edit the file to the correct combined result, stage it again, and inspect the staged diff. If the merge is still underway and recovery is unclear, abort and restart from a clean state.

## Coding challenge - solved

**Challenge:** Safely integrate `feature/report` only if a fast-forward is possible; if it is not, inspect the divergence instead of creating an unexpected merge.

**Solution:**

~~~sh
git status --short
git log --oneline --graph --decorate --all -12
git merge --ff-only feature/report
~~~

If Git refuses the fast-forward, stop and review the branch graph. Choose a merge or rebase strategy only after confirming the intended history.

## References

- [git merge strategies](https://git-scm.com/docs/merge-strategies)
