# Chapter 077 - Complete Solved Git Terminal Challenges

## How to use the challenges

Attempt each task in a disposable repository. Read the solution only after writing down the expected state. These tasks use safe names; replace sample branches and paths with names in your practice repository.

## Challenge 1 - Publish a focused branch

**Task:** Create a documentation branch, make one change, commit and publish it.

**Solved commands:**

~~~sh
git switch -c docs/start-here
git status --short
git add README.md
git diff --cached
git commit -m "Add getting started notes"
git push -u origin docs/start-here
git branch -vv
~~~

**Answer:** The branch tracks origin/docs/start-here and the commit is visible in its history.

## Challenge 2 - Recover from a merge conflict

**Task:** Keep both useful paragraphs in a conflicted file and complete the merge.

**Solved commands:**

~~~sh
git status
# Edit the file and remove conflict marker lines
git diff --check
git add guide.md
git merge --continue
git log --graph --oneline -6
~~~

**Answer:** The conflict is marked resolved only after the intended content is saved and staged.

## Challenge 3 - Remove a mistaken local commit but keep its edits

**Task:** Move the current branch back one commit while retaining the files for correction.

**Solved commands:**

~~~sh
git status
git reset --mixed HEAD~1
git status --short
git diff
~~~

**Answer:** The branch moves back and the former commit changes remain in the working tree unstaged. Never use this workflow to rewrite a shared commit without coordination.

## Challenge 4 - Ignore local output

**Task:** Ignore a generated build directory and inspect the matching rule.

**Solved commands:**

~~~sh
printf "build/\\n" >> .gitignore
git check-ignore -v build/result.bin
git status --short
git add .gitignore
git commit -m "Ignore generated build output"
~~~

**Answer:** New untracked files under build are ignored; already tracked files require separate index handling.

## Challenge 5 - Mark a release

**Task:** Tag the current release commit and publish the tag.

**Solved commands:**

~~~sh
git tag -a v1.2.0 -m "Release 1.2.0"
git show v1.2.0
git push origin v1.2.0
~~~

**Answer:** The annotated tag names the selected commit and appears on the remote after the push.

## Challenge 6 - Find a regression

**Task:** Use a repeatable test to narrow a regression to one commit.

**Solved commands:**

~~~sh
git bisect start
git bisect bad
git bisect good KNOWN_GOOD_COMMIT
git bisect run ./test-regression.sh
git bisect reset
~~~

**Answer:** Bisect reports the first change in the tested interval that transitions from good to bad, assuming the test is deterministic and the endpoints are correct.

## References

- [Git tutorial](https://git-scm.com/docs/gittutorial)
