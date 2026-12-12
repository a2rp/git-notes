# Chapter 080 - Follow a Four-Week Git Study Plan

## Study rhythm

Use 30–45 minute sessions. Spend about one third reading, one third running commands in a sandbox, and one third explaining the result in your own words. Keep a small log with the command, observed state, and lesson learned.

## Week 1 - Local foundations

- **Day 1:** Chapters 001–006. Initialize repositories, configure identity, track files.
- **Day 2:** Chapters 007–011. Stage selected content, commit, rename, tag, stash.
- **Day 3:** Chapters 012–015. Read history, compare diffs, blame lines, find help.
- **Day 4:** Chapters 016–021. Create branches, merge, use a safe workflow, understand remote and SSH basics.
- **Day 5:** Repeat the complete local workflow without notes and solve two exercises.

**Solved checkpoint:** Create a file, stage it, review the staged diff, commit, and verify with git show.

## Week 2 - Branch and remote collaboration

- **Day 1:** Chapters 022–026. SSH remotes, URL changes, pull, and push.
- **Day 2:** Chapters 027–031. Remote-tracking branches, upstreams, review workflow, static publishing.
- **Day 3:** Chapters 032–036. Graphical clients, forks, clone, review requests, revert.
- **Day 4:** Simulate two branches changing related lines; resolve the resulting conflict.
- **Day 5:** Publish a feature branch in a practice remote and describe its diff.

**Solved checkpoint:** Use git fetch, inspect the remote commits, pull with fast-forward-only, then publish a focused branch with upstream tracking.

## Week 3 - Recovery and advanced tools

- **Day 1:** Chapters 037–041. Reset, clean preview, amend, rebase, reflog.
- **Day 2:** Chapters 042–046. Recovery, ignore rules, attributes, large files, signing.
- **Day 3:** Chapters 047–051. Cherry-pick, bisect, conflicts, automation, hooks.
- **Day 4:** Chapters 052–054. Submodules, worktrees, advanced remote configuration.
- **Day 5:** Rehearse recovery in a disposable repository and explain each command before running it.

**Solved checkpoint:** Find a prior branch position with reflog, create a rescue branch, and inspect the recovered commit.

## Week 4 - Hosted workflows and review

- **Day 1:** Chapters 055–063. Hosted project setup and the first provider workflow.
- **Day 2:** Chapters 064–072. The second provider workflow and merge-request practice.
- **Day 3:** Chapters 073–076. Complete the assessment, glossary, terminal practice, and exercises.
- **Day 4:** Chapters 077–078. Solve the challenges and quiz without looking at answers first.
- **Day 5:** Chapters 079–080. Review the syllabus, repeat weak areas, and complete the final project.

## Final project - solved workflow

Create a repository for a small notes project. Add a README and ignore file. Create a feature branch, make a focused change, inspect and stage only intended files, commit with a clear message, publish the branch, and prepare a review summary. After integration, pull the stable branch and create an annotated version tag.

~~~sh
git switch main
git pull --ff-only
git switch -c docs/final-project
git status --short
git diff
git add README.md .gitignore
git diff --cached
git commit -m "Document final project workflow"
git push -u origin docs/final-project
git diff origin/main...HEAD
~~~

**Success checklist:** The branch is reviewable, the staged change contains no secrets, the commit message is clear, and the outgoing diff matches the task.

## If you miss a session

Resume at the next unfinished block rather than trying to double the workload. Repeat the command in the sandbox, write down the state transition, and revisit a topic after a few days to strengthen recall.

## References

- [Pro Git book](https://git-scm.com/book/en/v2)
