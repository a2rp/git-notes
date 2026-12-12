# Chapter 088 - Set Team Rules for Safer Collaboration

A repository becomes easier to maintain when a team agrees on how changes are reviewed, tested, merged, and released. Git supplies the history; hosting controls and automation help enforce the team's process.

## Protect important branches

For a shared default branch, configure the hosting service to require:

- changes to arrive through a reviewed change request;
- one or more approvals from the right reviewers;
- required automated checks to pass;
- conversations to be resolved before merge;
- restrictions on force-push and branch deletion.

Choose rules that match team size and risk. A tiny learning project may need only a review and passing tests; a production project may require designated owners and multiple checks. Keep an emergency access process documented.

## Assign ownership

A `CODEOWNERS` file can route review requests to people responsible for paths. Example:

~~~text
/docs/          @docs-team
/src/payments/  @payments-team
*.sql           @database-team
~~~

Use actual team or account names supported by your hosting service. Ownership rules request or require review only when paired with appropriate repository settings. Keep the file current as teams and paths change.

## Verify commits and releases

Commit signing can help a team verify that a commit was made using a key associated with a known contributor:

~~~sh
git config --global commit.gpgsign true
git config --global user.signingkey KEY_ID
git log --show-signature -1
~~~

Set this only after configuring a supported signing key. A valid signature confirms the signing key, not the correctness of the code. Make the policy clear before requiring signatures so contributors can set up their tools.

## Use automation as a gate

A basic continuous-integration check can build the project, run tests, and report failures against a proposed change. Require the relevant check before merge. Keep checks deterministic, reasonably fast, and explicit about what they validate.

Deployment permissions should be narrower than read access to the repository. Store deployment credentials in the hosting service's protected secret store, scope them to the needed environment, and require approvals for production when appropriate. Never store credentials in workflow files or commit logs.

## Hooks and local checks

Local hooks can run formatters, tests, or secret checks before a commit. Hooks are useful for feedback but can often be bypassed and may not be installed for every contributor. Treat server-side required checks as the enforcement point for shared policy.

Do not run an unfamiliar hook from a repository without inspecting it: hooks execute code on the developer's machine. Keep hooks small and document how to install and test them.

## A workable review path

~~~sh
git switch main
git pull --ff-only
git switch -c feature/validate-inputs
# make a focused change
git status --short
git diff
git add src/
git diff --cached
git commit -m "Validate incoming input"
git push -u origin feature/validate-inputs
~~~

Open a change request, wait for required reviews and checks, address feedback in focused commits, then merge using the repository's chosen strategy. Delete the short-lived branch after confirming the merge.

## Exercises - solved

1. **A test check is informative but people can still merge when it fails. How can the team enforce it?**  
   **Solution:** Configure the check as required for the protected target branch.
2. **Does a commit signature mean the code is safe?**  
   **Solution:** No. It helps verify which key signed the commit, but review and tests are still needed.
3. **Where should production deployment credentials live?**  
   **Solution:** In a protected secret store scoped to the deployment environment, never in source files or workflow text.

## Coding challenge - solved

**Challenge:** Propose a minimal safe merge policy for a small production repository.

**Solution:** Protect the default branch; require a reviewed change request, one independent approval, and passing build and test checks; prevent force-pushes; store deployment credentials in protected environment secrets; require approval before production deployment; and document who can handle urgent fixes. Review the policy periodically so obsolete checks do not block safe work.

## References

- [Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches)
