# Git Skills

Independently installable Agent Skills for Git workflows. The skills are designed for Codex and Claude Code, and the installer lets you select other supported agents.

| Skill | What it does |
| --- | --- |
| [`plan-commits`](skills/plan-commits/SKILL.md) | Groups changes into commits and provides one-line Conventional Commit messages, staging commands, and file links. |
| [`pr-description`](skills/pr-description/SKILL.md) | Drafts a concise PR or MR title and body from the current branch and can open the request when asked. |

## Install

From the project where you want to use Git Skills, run:

```sh
npx skills add luisescx/git-skills
```

In an interactive terminal, the installer guides you through any choices it needs. Installation is project-scoped by default. Open a fresh agent session after installation.

### Choose a skill or agent

Use `--skill` to select a skill by name:

```sh
npx skills add luisescx/git-skills --skill plan-commits
npx skills add luisescx/git-skills --skill pr-description
```

Use `-a` (short for `--agent`) to select the agent that should receive the skill. Pass multiple agent IDs separated by spaces to install to several agents at once:

```sh
# Codex only
npx skills add luisescx/git-skills --skill plan-commits -a codex

# Codex and Claude Code
npx skills add luisescx/git-skills --skill plan-commits -a codex claude-code
```

See the [supported agent IDs](https://github.com/vercel-labs/skills/blob/main/docs/agents.md#supported-agents) for other targets.

### List skills or install across projects

Use `--list` to see what the repository provides before installing. Add `-g` (short for `--global`) to install for your user account across projects.

```sh
npx skills add luisescx/git-skills --list
npx skills add luisescx/git-skills --skill plan-commits -a codex -g
```

### Install from a local checkout

From the project where you want to use the skill, pass the absolute path to your checkout of `git-skills`:

```sh
npx skills add /path/to/git-skills --skill plan-commits
```

## Use

### Plan commits

- For a manual review, ask: “Use plan-commits to group my changes and give me a message, staging command, and file links for each commit.”
- To have your agent commit, ask: “Use plan-commits to group my changes, then create the commits with the proposed messages.”

Planning reads the current staged, unstaged, and untracked changes. It leaves the repository and index as they were. When running the staging commands manually, check what was already staged before committing. A per-group `git add` command leaves previously staged paths in the index.

### Draft or open a PR or MR

- “Use pr-description to draft a PR title and body for this branch.”
- “Use pr-description to write the description in Portuguese and highlight the changes to search.”
- “Use pr-description to write the description and open an MR into `main`.”

Drafting uses committed changes and returns English text by default. Opening requires an explicit request and a destination branch. If the current branch needs publishing, that request also authorizes a normal push to its source remote.

## Evaluate

Run the output cases in disposable repositories and compare responses with and without each skill. Use the activation prompts to check natural-language discovery separately.

| Skill | Output | Activation |
| --- | --- | --- |
| `plan-commits` | [Output cases](skills/plan-commits/evals/evals.json) | [Activation prompts](skills/plan-commits/evals/activation.json) |
| `pr-description` | [Output cases](skills/pr-description/evals/evals.json) | [Activation prompts](skills/pr-description/evals/activation.json) |
