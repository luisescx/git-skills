---
name: pr-description
description: Draft a concise pull request or merge request title and description from the current Git branch. Use when asked to write a PR or MR description or explicitly asked to open a PR or MR.
---

# PR description

Write a copy-ready title and short body that help reviewers understand the work on the current branch. Keep drafting read-only, even when the user names a destination.

## Identify the committed work

1. Find the current named branch. If there is no Git repository, no commit, or a detached `HEAD`, explain what is missing and stop.
2. Inspect the branch's own reflog (`git reflog show --format='%H %gs' refs/heads/<branch>`). Prefer its recorded creation commit when it is an ancestor of `HEAD` and subsequent branch history supports that cut. Creating the local branch from its already-published counterpart, such as `origin/feature` for `feature`, records a checkout point. Discard it as evidence of where the work began. A rebase, reset, or other rewrite can also invalidate the creation point even if it remains an ancestor. A supported cut at `HEAD` means there are no commits in scope.
3. If the creation point is unavailable or invalid, compare merge bases between `HEAD` and distinct local branches. Exclude the current branch, its same-branch upstream, and refs at or beyond the current tip. Infer a cut only if the candidates support one closest common ancestor and the history offers no conflicting evidence. Report the inferred range separately from the draft. If there is no defensible boundary, explain the ambiguity and ask for the commit just before the branch work.
4. Read the commits in `base..HEAD` and the cumulative `git diff base HEAD`, using the resolved commit IDs. Describe the final effect after fixes and reversals. Leave staged, unstaged, and untracked changes out. If the selected commits leave no net changes, report that outcome.

Use local Git evidence to select the range independently of any PR destination, tracking branch, or prior conversation. A reflog is local and may be incomplete.

## Write the draft

Return a concise title and short Markdown body in English by default. Give the overall context, affected functionality, and changes that matter to reviewers. Use a paragraph for a small change and a few bullets where they help. Use natural language. Omit emojis, file-by-file inventories, checklists, and test instructions.

Follow the user's invocation for language, emphasis, length, or supplied motivation. Check factual claims against the committed changes and flag contradictions outside the copy-ready draft. See [examples](references/examples.md) for short drafts and invocation overrides.

## Open a PR or MR on request

Publish only when the user explicitly asks to open a request. Ask for a missing destination branch. Before any remote write, verify the current source branch and commit, the source remote repository and ref, the destination repository and branch, and access through the authenticated hosting tool. Surface an ambiguous remote or unavailable access as a blocker and provide the draft when available.

Look for an open request matching both repositories and branches. Return its link if found, leaving it intact. For a new request, the explicit opening request authorizes a normal push of the current branch if necessary. Compare the actual remote source ref with the inspected local commit. If the ref is missing or behind, push the current branch explicitly to that source ref and verify it points to the commit described. If the remote includes competing or newer work, or the push is rejected, report the blocker. Preserve remote history and avoid force pushes.

Use the host's authenticated tool to open the request with the draft title and body and return the link. Leave local changes uncommitted. The workflow ends when the request link or blocker is returned.
