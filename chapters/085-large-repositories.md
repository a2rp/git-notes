# Chapter 085 - Work Efficiently with Large Repositories

Large repositories can be slow to clone or check out. Git has options to reduce the files or history downloaded, but each option changes what is available locally.

## Sparse checkout: fewer working-tree paths

Sparse checkout keeps the repository history and index model, but checks out only selected paths. From a clone:

~~~sh
git sparse-checkout init --cone
git sparse-checkout set docs tools/cli
git sparse-checkout list
~~~

Cone mode is designed for selecting directories. Add another directory with `git sparse-checkout add services/api`. To return to a full checkout, use `git sparse-checkout disable`.

Sparse checkout is useful in a monorepo when you work on one area. It does not remove those other files from Git history or make private content safe to publish.

## Shallow clones: less commit history

~~~sh
git clone --depth 1 REPOSITORY_URL
git fetch --deepen=50
~~~

A shallow clone starts with only a limited history. Some history searches, merges, and ancestry checks may be incomplete until more history is fetched. To request full history later:

~~~sh
git fetch --unshallow
~~~

Use shallow clones for temporary builds or fast CI checkouts when the job does not need old history. Avoid them for release or investigation tasks that rely on complete ancestry unless you deepen first.

## Partial clones: defer some file contents

A partial clone can avoid downloading blobs until they are needed:

~~~sh
git clone --filter=blob:none REPOSITORY_URL
~~~

This requires server support and network access when missing objects are later requested. It is not the same as sparse checkout: partial clone limits which objects are initially transferred; sparse checkout limits the checked-out paths.

## Maintenance and object packing

Git may pack many objects into packfiles to save space and improve access. Common maintenance commands include:

~~~sh
git count-objects -vH
git maintenance run
git gc
~~~

Maintenance can use CPU and disk for a while. Normally Git performs routine maintenance as needed. Do not delete files from `.git/objects` or pack directories manually. Use Git's own maintenance commands and keep a backup before unusual repository repair work.

## Find large objects before they cause trouble

A basic repository size check:

~~~sh
git count-objects -vH
git ls-tree -r -l HEAD
~~~

The second command shows sizes for files in the current tree where available. A file removed from the current version may still be present in old commits. If a large or private file entered history, deleting it from the working tree does not remove historical copies; follow the sensitive-data cleanup process.

## Exercises - solved

1. **Check out only `docs` and `tools/cli` in a monorepo.**  
   **Solution:** `git sparse-checkout init --cone` followed by `git sparse-checkout set docs tools/cli`.
2. **A shallow clone gives incomplete history results.**  
   **Solution:** Fetch more history with `git fetch --deepen=50`, or use `git fetch --unshallow` when complete history is needed.
3. **Can sparse checkout hide sensitive files from repository history?**  
   **Solution:** No. It changes the working-tree selection only; it is not access control or history removal.

## Coding challenge - solved

**Challenge:** Configure a temporary clone to check out only `docs/` and `examples/`, confirm the selected directories, then restore all paths.

**Solution:**

~~~sh
git sparse-checkout init --cone
git sparse-checkout set docs examples
git sparse-checkout list
git sparse-checkout disable
~~~

The final command disables sparse checkout so the full tracked tree is available again.

## References

- [Partial clone](https://git-scm.com/docs/partial-clone)
