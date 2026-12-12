# Chapter 044 - Control File Behavior with Attributes

## Core idea

A .gitattributes file assigns rules by path. Common uses include line-ending normalization, diff treatment, merge drivers, and excluding generated files from archives. Attributes are versioned so collaborators share consistent repository behavior.

## Command examples

~~~sh
printf "* text=auto\\n*.png binary\\n" > .gitattributes
git check-attr text -- README.md
git check-attr diff -- image.png
git add --renormalize .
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

**Question:** What does text=auto help with?

**Answer:** It asks Git to detect text files and normalize line endings in the repository while applying checkout rules.

**Check:** Inspect the relevant index, attribute, or signature state with the commands shown before committing.

## Terminal coding challenge - solved

**Task:** Add a simple text and binary rule, then inspect the attribute Git applies.

**Solution:**

~~~sh
printf "* text=auto\\n*.png binary\\n" > .gitattributes
git check-attr text -- README.md
git check-attr diff -- image.png
~~~

**Verification:** Review the generated configuration and run the verification command. Keep credentials and private signing material outside the repository.

## Remember

Repository configuration is shared with collaborators. Make its effect explicit and check the diff before publishing it.

## References

- [gitattributes](https://git-scm.com/docs/gitattributes)
