# Plan Commits Design

## Purpose

Package the user's commit-planning workflow as an independently installable Agent Skill for Codex and Claude Code. The plan should support manual review and give the host agent enough detail to execute it when explicitly requested.

## Behavior

- Inspect the current repository's staged and unstaged changes and untracked files reported by Git. Use the selected repository and honor any narrower scope the user specifies.
- Group files by the intent of their changes. Keep each affected file whole and assign it to exactly one proposed commit. Treat both paths of a rename as one change.
- Present each group in commit order with a single-line English Conventional Commit message, a copyable `git add` command scoped to that group's paths, and clickable links to the affected files. For a deleted file or another path the host cannot open, display the path so it remains visible in the plan.
- Use a concise subject in the form `type(scope): summary`, with an optional scope and `!` when the commit introduces a breaking change. Omit the body and all footers, including `Co-authored-by:`. Preserve the generated subject if the host agent is asked to commit.
- Keep planning read-only. If the user explicitly requests commits, the host agent handles execution. It must account for paths already staged so each commit contains only its planned group.

## Approaches

- **Independent skills, selected.** Each skill ships its own instructions and supporting files. This supports individual installation through the Skills CLI and lets us validate commit planning before designing PR skills.
- **Shared conventions and references.** This would reduce duplication once multiple skills use the same material, but would require packaging shared files for each individual installation.

## Repository layout

- `README.md` lists the skill, explains installation by name, and shows usage in Codex and Claude Code.
- `skills/plan-commits/SKILL.md` contains concise English instructions and Agent Skills frontmatter. The description identifies both the workflow and the prompts that should activate it.
- `skills/plan-commits/references/examples.md` contains complete example plans, including multiple commits. The main skill links to examples where they help.

The first release covers commit planning. PR skills, a commit execution skill, an end-to-end workflow, and bundled scripts can be considered separately.

## Validation and implementation decisions

Verify individual installation and discoverability in Codex and Claude Code. Check representative English and Portuguese prompts, including a request that should leave the skill inactive. Check that a plan covers staged, unstaged, and untracked changes, keeps each file whole, generates messages without co-author trailers, and provides links the host can open. Use synthetic examples since no historical split was provided.

Use the [Agent Skills specification](https://agentskills.io/specification), [authoring guidance](https://agentskills.io/skill-creation/best-practices), [description optimization guide](https://agentskills.io/skill-creation/optimizing-descriptions), and [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/). Leave the exact example changes, optional scope guidance, and host-specific link formatting to implementation and validation.
