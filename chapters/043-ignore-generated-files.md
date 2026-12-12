# Chapter 043 - Ignore Generated and Local Files

## Core idea

A .gitignore file lists untracked paths Git should ignore. Patterns apply relative to the file location unless rooted or directory-scoped. Ignore rules do not stop tracking a file already committed; remove it from the index while keeping the local file when needed.

## Command examples

~~~sh
printf "build/\\n.env\\n*.log\\n" > .gitignore
git check-ignore -v build/output.o
git rm --cached .env
git status --short
~~~

The exact output depends on repository state and installed tools. Verify each path and configured setting before applying rules to a shared project.

## Worked explanation

Use the inspection command first to see which rule applies. Then make the smallest repository change, review the staged diff, and confirm that collaborators can reproduce the behavior from versioned configuration.

## Common mistakes

- Assuming ignore rules untrack files that were already committed.
- Rewriting line endings without checking the resulting diff.
- Committing private keys, local secrets, or generated binary data.
- Assuming a signature or file pointer contains or validates the full underlying content.

## Exercises - solved

**Question:** Why can a file listed in .gitignore still appear as modified?

**Answer:** Because ignore rules affect untracked files, not paths already tracked by Git.

**Check:** Inspect the relevant index, attribute, or signature state with the commands shown before committing.

## Terminal coding challenge - solved

**Task:** Ignore local environment and generated output while preserving a tracked local file on disk.

**Solution:**

~~~sh
printf ".env\\nbuild/\\n" > .gitignore
git rm --cached --ignore-unmatch .env
git status --short
~~~

**Verification:** Review the generated configuration and run the verification command. Keep credentials and private signing material outside the repository.

## Remember

Repository configuration is shared with collaborators. Make its effect explicit and check the diff before publishing it.

## References

- [gitignore](https://git-scm.com/docs/gitignore)
