# Working in this repo

- **`main` is protected; never push to it.** Work goes through a batch branch (see "PR workflow"), and Jesse reviews and merges the batch PR.
- **Ship work through the batch PR, not issues.** This repo has no issue tracker. Design questions go in the batch PR description.

## PR workflow
Work ships in themed batches, and Jesse reviews one PR per batch. These rules are a copy of "PR workflow" in Jesse's dotfiles (`agents/AGENTS.md`), which is the master. Don't change them here alone; propose a change in the batch PR description.
- **One batch, one PR.** Each batch has one integration branch, `batch/<name>`, cut from `main`, and one PR from it into `main`. That PR is Jesse's only review item. The first agent in a batch opens it. Open it ready for review, never as a draft. Never open any other PR to `main`.
- **One sub-branch per thread.** Cut one short branch from the batch branch for your whole area and make one commit per finding. Work in your own clone or git worktree; never switch the branch of Jesse's main checkout. Stay in the files your kickoff assigns, and note anything outside them in the batch PR description instead of editing it.
- **Batch of one.** If a batch has only one thread, that thread works directly on the batch branch and skips the sub-branch.
- **Merging in.** When your area is done, fetch, rebase your sub-branch on the latest `origin/batch/<name>`, resolve conflicts yourself, and run `npx --yes html-validate@9 index.html` (what CI runs). Then `git merge --no-ff` it into the batch branch and push. One agent merges at a time: if your push is rejected, someone merged first, so fetch and repeat from the rebase. After the push succeeds, delete your sub-branch on GitHub with `git push origin --delete <sub-branch>`, and locally with `git branch -d <sub-branch>` once no worktree has it checked out.
- **Merging out.** Only Jesse merges the batch PR into `main` and deploys. He uses a merge commit, never a squash, so one thread's work reverts alone with `git revert -m 1 <merge-commit>` and one finding with `git revert <commit>`. When Jesse asks an agent to merge a pull request, the agent runs `prmerge <pr>`, never `gh pr merge` or a bypass merge. Jesse's bypass skips required checks, and prmerge refuses until every check passes.
- **Flags.** A feature flag is optional. Use an off-by-default flag when it helps you ship a large user-facing feature in stages, but a feature doesn't need one to merge.
- **Hotspots.** None listed yet. When files start colliding, list the ones touched by the most merged PRs here. A batch assigns each one to a single thread.
