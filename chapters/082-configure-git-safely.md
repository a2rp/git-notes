# Chapter 082 - Configure Git Safely Across Projects

Git settings can apply to every repository, one repository, or one worktree. Choosing the right scope prevents a project-specific preference from surprising you elsewhere.

## Configuration scopes

- **System:** for all users on a computer; commonly managed by an administrator.
- **Global:** for the current user, usually `~/.gitconfig` or `~/.config/git/config`.
- **Local:** for the current repository in `.git/config`.
- **Worktree:** for one linked worktree when the repository enables the worktree configuration extension.
- **Command scope:** passed to one Git command with `git -c key=value`.

For the same setting, more specific scopes generally override broader scopes. Inspect a value and where it came from:

~~~sh
git config --show-origin --show-scope --get user.name
git config --list --show-origin
~~~

Review output before sharing it. Configuration can contain private paths, usernames, or helper commands.

## Set and remove values deliberately

~~~sh
git config --global user.name "Ashish Ranjan"
git config --global user.email "you@example.invalid"
git config --local pull.ff only
git config --global init.defaultBranch main
git config --global --unset alias.co
~~~

Use `--local` for a repository-only choice, such as a project-specific signing key. Avoid setting identity or behavior globally if only one project needs it.

A temporary override applies to a single command:

~~~sh
git -c core.quotepath=false status
~~~

## Conditional configuration

You can include settings only for repositories under a folder. In a global config file:

~~~ini
[includeIf "gitdir/i:D:/work/company/"]
    path = D:/work/company/.gitconfig
~~~

The included file can hold a work identity or internal aliases. Keep it outside public repositories if it contains private information. Check the effective value with `git config --show-origin --get user.email` from a repository in that folder.

## Credentials and authentication

Git credentials are separate from commit identity. Prefer the operating system's credential manager or a supported SSH agent. Avoid putting access tokens in remote URLs, scripts, shell history, or repository config.

~~~sh
git remote -v
git config --show-origin --get-all credential.helper
~~~

If a token was exposed, revoke it at the hosting service first, then remove the saved credential using the credential manager. Changing the remote URL does not invalidate a leaked token. Never print credential stores into logs or paste them into a support message.

For a one-time command, Git's credential protocol can be used by a trusted helper; do not invent a plaintext credential file. Credential helpers should be installed and selected according to the operating system's secure credential store.

## Line endings and whitespace

Teams may choose a shared `.gitattributes` policy and individual checkout behavior. A common text setting is:

~~~gitattributes
* text=auto
~~~

Inspect how Git sees changes before changing line-ending settings:

~~~sh
git diff --check
git config --show-origin --get core.autocrlf
~~~

Avoid repeatedly switching `core.autocrlf` in an existing project; that can make many files appear modified. Agree on a repository policy first.

## Exercises - solved

1. **Set a preference in only the current repository.**  
   **Solution:** Run `git config --local pull.ff only` inside that repository.
2. **Find which file supplied `user.email`.**  
   **Solution:** Use `git config --show-origin --show-scope --get user.email`.
3. **A token was accidentally committed. Is deleting it from the latest file enough?**  
   **Solution:** No. Revoke the token immediately. It may remain in history, clones, caches, or logs, so coordinate history cleanup too.

## Coding challenge - solved

**Challenge:** Configure a repository to reject non-fast-forward pulls and verify the value's source.

**Solution:**

~~~sh
git config --local pull.ff only
git config --show-origin --show-scope --get pull.ff
~~~

The returned scope should be `local`, and the origin should be this repository's config file.

## References

- [git config](https://git-scm.com/docs/git-config)
