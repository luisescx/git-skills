---
name: plan-commits
description: Plan Git commits from repository changes. Use when asked to group changed files into commits, prepare Conventional Commit messages for current changes, or provide per-commit git add commands and file links.
---

# Plan commits

Turn the current changes into a plan the user can review and run. During planning, inspect the repository without staging files, editing files, or creating commits. When the user explicitly asks the host to commit, hand it the plan and exact subjects. The host must account for files already staged so each commit contains only its group.

## Inspect and group changes

1. Identify the repository root and inspect Git status, staged and unstaged diffs, and relevant untracked files. Expand untracked directories to individual files with `git status --short --untracked-files=all`. Include all changes reported by Git within the requested scope. If there is no Git repository or no change in scope, say so and stop.
2. Group by intent. Keep a change and its supporting tests or documentation together when they serve the same purpose. Put unrelated changes in separate commits and order dependent groups after their prerequisites.
3. Assign each changed file to exactly one group. Consider the staged and unstaged portions of a file together. Keep both paths of a rename in the same group. If a file ties two otherwise independent groups together, combine those groups or explain the grouping choice.

## Present the plan

Use this format for each group. In the staging command, use only group paths that exist on disk or are still tracked in the index. Include the missing source of an unstaged rename or deletion if it is still in the index. If a removal is already staged and its path is absent from disk and the index, label it as already staged and omit it from the command. If every path is already staged with no remaining change to stage, say that no staging command is needed. Use literal Git pathspecs, quote each path for the user's shell, and escape embedded quote characters. The example assumes a POSIX shell and is run from the repository root.

~~~markdown
### docs: clarify installer setup

```sh
git --literal-pathspecs add -A -- 'README.md'
```

- [README.md](/absolute/path/to/repository/README.md)
~~~

Use a concise English Conventional Commit subject in the form `type(scope): summary` or `type: summary`. Use `!` after the type or scope for a breaking change. Each message consists of exactly one line. Omit emojis, the body, and all footers, including `Co-authored-by:`.

Use the host's clickable local file link format for files that exist. Show the path as text for deleted files or paths the host cannot open. For a rename, show both paths and link the destination when possible.

Before returning the plan, compare it with the in-scope Git changes. Confirm that each file appears in exactly one group, each staging command covers the group's changes that still need staging without including other groups, and each subject follows the one-line format and contains no emojis. In a plan-only response, show only the staging command for each group and leave other index operations and commit commands out of the plan. If the index already contains staged files, note that running a staging command leaves unrelated staged files in the index.

If a tracked file was replaced by a directory, a staging command for the old path can stage the new directory contents. Keep the replacement together when all affected paths are in scope. If that would stage another group's file or exceed the requested scope, explain the conflict before offering a staging command. Use `git add --dry-run` to check the affected paths when they are ambiguous.

See [example plans](references/examples.md) for a single commit and a plan with separate changes.
