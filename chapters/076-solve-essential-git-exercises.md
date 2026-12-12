# Chapter 076 - Solve Essential Git Exercises

## Exercises - solved

Run these in a disposable repository.

1. **Initialize a repository.**  
   **Solution:** git init, then git status.

2. **Stage one file only.**  
   **Solution:** git add README.md, then git diff --cached -- README.md.

3. **Rename a tracked file.**  
   **Solution:** git mv old.md new.md, then inspect git diff --cached.

4. **Create a branch.**  
   **Solution:** git switch -c feature/notes, then git branch --show-current.

5. **Inspect staged versus unstaged changes.**  
   **Solution:** Use git diff for unstaged changes and git diff --cached for staged changes.

6. **Save untracked work in a stash.**  
   **Solution:** git stash push -u -m "Pause work", then git stash list.

7. **Compare a branch with main.**  
   **Solution:** git diff main...feature/notes.

8. **Set a remote upstream on first push.**  
   **Solution:** git push -u origin feature/notes.

9. **Create an annotated version tag.**  
   **Solution:** git tag -a v1.0.0 -m "First version", then git show v1.0.0.

10. **Preview clean candidates.**  
    **Solution:** git clean -nd. Review paths before considering any deletion command.

11. **Undo a published commit safely.**  
    **Solution:** git revert COMMIT_ID, inspect the new commit, then push.

12. **Find a prior branch position.**  
    **Solution:** git reflog, then create a rescue branch at the selected entry.

## Solved multi-step exercise

**Task:** Make a focused change on a branch, commit it, publish it, and prepare a review.

**Solution:**

~~~sh
git switch main
git pull --ff-only
git switch -c docs/quickstart
# edit the intended file
git status --short
git diff
git add README.md
git diff --cached
git commit -m "Add quickstart instructions"
git push -u origin docs/quickstart
git diff origin/main...HEAD
~~~

The outgoing diff contains only the staged quickstart change. The published branch tracks origin/docs/quickstart and is ready for review.

## References

- [Pro Git book](https://git-scm.com/book/en/v2)
