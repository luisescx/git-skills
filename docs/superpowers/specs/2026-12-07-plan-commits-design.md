# Plan Commits Design

## Purpose

Package the user's commit-planning workflow as an independently installable Agent Skill for Codex and Claude Code. The plan should support manual review and give the host agent enough detail to execute it when explicitly requested.

## Behavior

- Inspect the current repository's staged and unstaged changes and untracked files reported by Git. Use the selected repository and honor any narrower scope the user specifies.
- Group files by the intent of their changes. Keep each affected file whole and assign it to exactly one proposed commit. Treat both paths of a rename as one change.
- Present each group in commit order with a single-line English Conventional Commit message, a copyable `git add` command scoped to that group's paths, and clickable links to the affected files. For a deleted file or another path the host cannot open, display the path so it remains visible in the plan.
- Use a concise subject in the form `type(scope): summary`, with an optional scope and `!` when the commit introduces a breaking change. Omit the body and all footers, including `Co-authored-by:`. Preserve the generated subject if the host agent is asked to commit.
- Keep planning read-only. If the user explicitly requests commits, the host agent handles execution. It must account for paths already staged so each commit contains only its planned group.
- Before returning the plan, check that each in-scope file appears exactly once, each staging command matches its group, and every message is a single Conventional Commit subject. Correct mismatches before presenting the plan.

## Approaches

- **Independent skills, selected.** Each skill ships its own instructions and supporting files. This supports individual installation through the Skills CLI and lets us validate commit planning before designing PR skills.
- **Shared conventions and references.** This would reduce duplication once multiple skills use the same material, but would require packaging shared files for each individual installation.

## Repository layout

- `README.md` lists the skill, explains installation by name, and shows usage in Codex and Claude Code.
- `skills/plan-commits/SKILL.md` contains concise English instructions and Agent Skills frontmatter. The description identifies both the workflow and the prompts that should activate it.
- `skills/plan-commits/references/examples.md` contains complete example plans, including multiple commits. The main skill links to examples where they help.

The first release covers commit planning. PR skills, a commit execution skill, an end-to-end workflow, and bundled scripts can be considered separately.

## Skill authoring

- Start with `name: plan-commits` and this description: “Plan Git commits from repository changes. Use when asked to group changed files into commits, prepare Conventional Commit messages for current changes, or provide per-commit git add commands and file links.”
- Keep the body focused on inspection, grouping, and one output template. Link to `references/examples.md` for a single-commit example and a multi-commit example.
- Omit the experimental `allowed-tools` field for the first release. The instructions permit read-only inspection of repository status, diffs, and relevant files during planning. Present the staging commands for the user or host to run separately.

## Validation and implementation decisions

Keep reusable output cases in `skills/plan-commits/evals/evals.json` with synthetic inputs and observable assertions. Cover a single coherent change, multiple groups with staged, unstaged, and untracked changes, and an already-clean repository. Check complete file coverage, no duplicate file assignment, exact staging commands, one-line messages without trailers, usable file links, and no repository mutation during planning.

Include a rename and a path containing spaces in the output cases. Run identical prompts and fixtures with and without the skill in each client, using the same model and settings. Record evidence against the same assertions for both runs.

Verify individual installation and explicit invocation in Codex and Claude Code. Separately check automatic activation with representative English and Portuguese prompts, including close pairs such as “Suggest commits for these changes” and “Explain the Conventional Commits format.” Repeat borderline cases and reserve prompts in each class for final validation if the description is revised. Keep activation prompts separate from output cases so a valid plan does not mask an activation failure.

Use the [Agent Skills specification](https://agentskills.io/specification), [authoring guidance](https://agentskills.io/skill-creation/best-practices), [description optimization guide](https://agentskills.io/skill-creation/optimizing-descriptions), and [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/). Leave the exact example changes, optional scope guidance, and host-specific link formatting to implementation and validation.
