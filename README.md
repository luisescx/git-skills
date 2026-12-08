# Git Skills

Independently installable Agent Skills for Git workflows in Codex and Claude Code.

| Skill | What it does |
| --- | --- |
| [`plan-commits`](skills/plan-commits/SKILL.md) | Groups changes into commits and provides one-line Conventional Commit messages, staging commands, and file links. |

## Install

From the project where you want to use the skill, run the following command with the repository owner's GitHub username in place of `OWNER`.

```sh
npx skills add OWNER/git-skills --skill plan-commits -a codex claude-code
```

For a local checkout, use its absolute path as the source. To check discovery from the root of this checkout, run:

```sh
npx skills add . --list
```

Open a fresh session in your agent after installation.

## Use

- For a manual review, ask: “Use plan-commits to group my changes and give me a message, staging command, and file links for each commit.”
- To have your agent commit, ask: “Use plan-commits to group my changes, then create the commits with the proposed messages.”

Planning reads the current staged, unstaged, and untracked changes. It leaves the repository and index as they were. When running the staging commands manually, check what was already staged before committing. A per-group `git add` command leaves previously staged paths in the index.

## Evaluate

Use the [output cases](skills/plan-commits/evals/evals.json) to reproduce small test repositories and compare responses with and without the skill. Use the separate [activation prompts](skills/plan-commits/evals/activation.json) to check discovery from natural-language requests in each client.
