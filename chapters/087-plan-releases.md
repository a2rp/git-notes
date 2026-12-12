# Chapter 087 - Plan Releases with Versions and Tags

A release is a named, reviewed point in project history that users can identify and reproduce. A tag provides a stable name for a commit; a release process adds validation, notes, and distribution steps around it.

## Choose a version

Semantic versioning commonly uses `MAJOR.MINOR.PATCH`:

- Increase **MAJOR** for an incompatible change.
- Increase **MINOR** for backward-compatible functionality.
- Increase **PATCH** for backward-compatible fixes.

For an early project, teams may use `0.x` versions to signal that compatibility is not yet promised. Pre-release identifiers such as `2.0.0-rc.1` can mark candidates. Agree on a policy and document exceptions.

## Prepare a release candidate

Before tagging:

1. Ensure the intended commit is on the release branch.
2. Review the complete diff since the previous release.
3. Run the project's tests and build.
4. Update version metadata and release notes.
5. Confirm dependencies, migration steps, and known limitations.

~~~sh
git status --short --branch
git log --oneline v1.4.2..HEAD
git diff --stat v1.4.2..HEAD
git tag --list --sort=-version:refname
~~~

Use the actual previous release tag in place of `v1.4.2`.

## Create and publish a tag

An annotated tag records a message and tagger metadata:

~~~sh
git tag -a v1.5.0 -m "Release 1.5.0"
git show --stat v1.5.0
git push origin v1.5.0
~~~

To publish all local tags, use `git push origin --tags` only after reviewing which tags will be sent. Avoid force-moving published version tags. If a release tag points to the wrong commit, coordinate a correction clearly instead of silently replacing the reference.

A signed annotated tag can add an identity check when signing keys and verification policy are configured:

~~~sh
git tag -s v1.5.0 -m "Release 1.5.0"
git verify-tag v1.5.0
~~~

Signing supports verification; it does not prove the software is safe or that the release process was correct.

## Release notes and support branches

Release notes should state what changed, who needs to act, migration or configuration steps, known issues, and the source commit. Keep them understandable to the people consuming the release.

When supporting older versions, a maintenance branch may receive selected fixes. Apply a reviewed fix to the appropriate branch, test it there, and release a new patch version. Avoid letting long-lived release branches drift without a clear support policy.

## Reproduce the release source

Record the exact tag and commit used for a build:

~~~sh
git rev-parse v1.5.0
git checkout --detach v1.5.0
~~~

A detached checkout is suitable for inspection or building. Do not commit release work from a detached state unless you intentionally create or switch to a branch.

## Exercises - solved

1. **A backward-compatible bug fix is released after `3.2.1`. Which version component usually changes?**  
   **Solution:** The patch component, producing `3.2.2` under the stated policy.
2. **Why prefer an annotated release tag?**  
   **Solution:** It carries a message and tagger metadata and can be signed; it documents the release marker more clearly than a lightweight tag.
3. **How do you publish one reviewed tag?**  
   **Solution:** Verify it with `git show v1.5.0`, then run `git push origin v1.5.0`.

## Coding challenge - solved

**Challenge:** Create a release tag for the current reviewed commit, verify what it points to, and push only that tag.

**Solution:**

~~~sh
git status --short
git tag -a v1.5.0 -m "Release 1.5.0"
git show --no-patch --decorate v1.5.0
git push origin v1.5.0
~~~

Replace the sample version with the next version required by the project's release policy. Confirm the working tree and commit before tagging.

## References

- [Git tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
