# Chapter 045 - Track Large Assets with Large-File Storage

## Core idea

Large-file storage keeps a small pointer in ordinary Git history and stores file content in a separate object service. Install its client, initialize it per user or repository, track patterns, then commit the generated attributes and pointer. Collaborators need the client to download full content.

## Command examples

~~~sh
git lfs install
git lfs track "*.psd"
git add .gitattributes design.psd
git lfs ls-files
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

**Question:** Why should tracking rules be committed with the project?

**Answer:** The committed attributes tell every clone which paths use large-file pointers and how to filter their content.

**Check:** Inspect the relevant index, attribute, or signature state with the commands shown before committing.

## Terminal coding challenge - solved

**Task:** Track a large design file and verify that its rule and pointer are staged.

**Solution:**

~~~sh
git lfs track "*.psd"
git add .gitattributes design.psd
git diff --cached
git lfs ls-files
~~~

**Verification:** Review the generated configuration and run the verification command. Keep credentials and private signing material outside the repository.

## Remember

Repository configuration is shared with collaborators. Make its effect explicit and check the diff before publishing it.

## References

- [Git LFS](https://git-lfs.com/)
