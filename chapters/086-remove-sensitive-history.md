# Chapter 086 - Remove Sensitive Data from Git History

A password, token, private key, or personal record is exposed as soon as it is committed to a shared repository. Deleting the file in a later commit does not erase older commits. Treat it as a security incident, not just a cleanup task.

## First contain the exposure

1. **Revoke or rotate the credential immediately.** A history rewrite cannot make an already exposed key trustworthy again.
2. Identify what was exposed, where it was used, and whether access logs show use.
3. Notify repository collaborators and pause pushes while coordinating cleanup.
4. Check build logs, release artifacts, forks, caches, and deployment copies where the value may also have been copied.

Do not paste the secret into commands, chat, issue trackers, or shell history while investigating.

## Remove a file from every commit

Use a dedicated history-rewriting tool such as `git-filter-repo` in a fresh mirror or disposable clone, and read its local help before running a rewrite. Example for removing one path:

~~~sh
git clone --mirror REPOSITORY_URL cleanup.git
cd cleanup.git
git filter-repo --sensitive-data-removal --invert-paths --path config/secrets.env
~~~

The exact options depend on the installed tool version. If the value appears in other paths or as text inside files, remove or replace every occurrence. Rewriting changes commit IDs and can affect branches and tags; inspect the tool's report and the rewritten refs before publishing.

After review, restore the remote if the rewrite tool removed it, then publish rewritten refs only with team coordination:

~~~sh
git remote -v
git remote add origin REPOSITORY_URL
git push --force --mirror origin
~~~

A mirror force-push replaces all advertised refs. Confirm the target URL and get agreement from collaborators first. Never use this as a routine way to resolve a normal conflict.

## Collaborator and clone cleanup

After a history rewrite, collaborators should stop pushing old clones. They should make a backup of uncommitted work, then re-clone or carefully reset their local refs to the rewritten repository. Merging old branches can reintroduce the exposed history.

Also remove secret files from releases, artifacts, deployment bundles, and caches where possible. Ask the hosting service to purge cached views if needed. Forks and downloaded clones may remain outside your control, which is another reason the credential must be revoked.

## Prevent another exposure

- Keep credentials in a secret manager or environment variables, not source files.
- Add local secret files to `.gitignore`, and commit safe examples such as `.env.example` without real values.
- Use secret scanning and pre-commit checks as extra barriers, not as a substitute for careful review.
- Use least-privilege credentials with expiration and rotate them regularly.
- Review staged changes with `git diff --cached` before committing.

Example ignore rules:

~~~gitignore
.env
.env.*
!.env.example
*.pem
secrets/
~~~

Ignore rules stop future untracked files from being added automatically. They do not erase already tracked content or history.

## Exercises - solved

1. **A token was committed and then deleted in a later commit. Is it safe?**  
   **Solution:** No. Revoke or rotate it immediately; old commits may still contain it.
2. **What should happen before force-pushing rewritten history?**  
   **Solution:** Confirm the correct repository, coordinate a push freeze, inspect rewritten refs, and inform collaborators because their old clones can reintroduce the history.
3. **Does adding `.env` to `.gitignore` remove a previously committed `.env`?**  
   **Solution:** No. It only affects untracked files going forward. Remove it from the index if needed and rewrite history if sensitive content was exposed.

## Coding challenge - solved

**Challenge:** A real credential was committed in `config/secrets.env`. Outline the safe response without printing the credential.

**Solution:** Revoke the credential first; create a cleanup clone; use a reviewed history-rewrite operation to remove the path from all refs; inspect the rewritten history; coordinate collaborators; publish rewritten refs with an approved force-push; clean related artifacts and caches; then add ignore rules and a safe example file. Rotate any dependent systems to the new credential.

## References

- [GitHub removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
