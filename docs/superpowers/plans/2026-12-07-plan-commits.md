# Plan Commits Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox syntax for tracking.

**Goal:** Ship an independently installable skill that produces reviewable Git commit plans in Codex and Claude Code.

**Architecture:** A concise `SKILL.md` supplies the planning workflow and output template. Optional examples and reusable evaluation cases live inside the skill directory. The repository README documents installation and use.

**Tech Stack:** Agent Skills, Markdown with YAML frontmatter, Git, Skills CLI, JSON evaluation cases.

**Spec:** [Plan Commits Design](../specs/2026-12-07-plan-commits-design.md).

## Global Constraints

- Use English for shipped content and commit subjects. Evaluate activation with English and Portuguese prompts.
- Keep each file whole and include staged, unstaged, and untracked changes unless the user limits scope.
- Use one English Conventional Commit subject per group, with optional scope and no body, footers, or co-author trailers.
- Keep planning read-only. The host agent handles any explicitly requested commit execution. Leave `allowed-tools` absent.
- Keep the skill self-contained and use relative paths for bundled references.

## File Map

- `skills/plan-commits/SKILL.md` contains discovery metadata, the workflow, and the output template.
- `skills/plan-commits/references/examples.md` shows single-commit and multi-commit plans.
- `skills/plan-commits/evals/evals.json` defines output cases and their assertions.
- `skills/plan-commits/evals/activation.json` defines positive, negative, and reserved activation prompts.
- `README.md` documents individual installation and manual or host-executed use.

## Review Focus

- A file changed both inside and outside the index must appear once with both changes considered.
- A rename must stay together and stage both paths. Deleted paths must remain visible in the plan.
- Paths containing spaces or shell metacharacters must produce copyable staging commands.
- A request naming specific files must exclude other paths, even when another file is already staged.
- An adjacent request such as explaining Conventional Commits must leave automatic activation inactive.

### Task 1 — Author and evaluate the planning workflow

**Interface:** A live repository and optional file scope go in. Each proposed group provides its one-line subject, one file-scoped staging command, and file links or visible fallback paths.

- [ ] Write `evals/evals.json` with `skill_name` and an `evals` array. Give each case an id, prompt, expected output, reproducible fixture setup, and assertions. Cover one change, multiple groups, explicit file scope, and a clean tree. In the multi-group fixture, include a partially staged file, staged rename, deletion, and untracked path with spaces and a shell metacharacter.
- [ ] Run the prompts without the skill on fresh copies of each fixture in each client. Record the model, settings, output, and observed pass or fail per assertion as the baseline. Allow baseline passes where the host already meets an assertion.
- [ ] Write `SKILL.md` with the name and initial description from the spec. Direct the agent to inspect tracked staged and unstaged diffs and untracked files, group by intent, and honor file scope. Provide a short template for the subject, staging command, and file links. Tell the agent to check coverage, uniqueness, staging commands, and subject format before showing the plan. Include path-safe argument handling and rename or deletion fallback. Keep host execution outside the workflow.
- [ ] Write `references/examples.md` using the same output template for a single commit and multiple commits. Include a quoted path in a staging example and link to the examples from the skill.
- [ ] Repeat the baseline cases with the skill explicitly active and the same settings. Grade both runs against the same assertions. Verify that HEAD, index, and working tree are preserved in plan-only runs. Execute generated staging commands only in disposable fixture copies and compare staged paths against each proposed group. Open supported file links in both clients. Recheck Conventional Commit subjects and compare the outputs for grouping quality.
- [ ] Validate the JSON with `rtk proxy python3 -m json.tool skills/plan-commits/evals/evals.json` and check the staged diff with `rtk proxy git diff --cached --check`. Commit as `feat: add plan-commits skill`.

### Task 2 — Verify discovery and document installation

**Interface:** The installable identifier is `plan-commits` and discovery uses its frontmatter.

- [ ] Write `evals/activation.json` with prompts labeled by expected activation and split into tuning and validation sets. Include both languages and both labels in each set. Cover planning, per-commit staging commands, explaining Conventional Commits, showing history, and requesting a PR description.
- [ ] Use the installed Skills CLI via `rtk proxy npx skills add . --list` to confirm discovery. From a disposable consumer project, use the absolute source checkout path with `--skill plan-commits -a codex claude-code` and confirm both clients can discover and explicitly invoke the installed skill in fresh sessions.
- [ ] Run automatic activation prompts in fresh sessions and confirm from the client trace whether the skill loaded. Run borderline prompts three times per client. If the description needs revision, tune using the tuning set and then check the reserved prompts in both clients. Record any client where activation evidence is unavailable separately from observed results.
- [ ] Write the root README with the catalog, individual installation from an owner/repo placeholder until the remote is known, local verification instructions, and examples of planning only and asking the host to execute the plan. Explain that planning leaves existing staged changes intact and that a grouped plan does not isolate pre-staged files when the user runs commands manually.
- [ ] Validate the activation JSON with `rtk proxy python3 -m json.tool skills/plan-commits/evals/activation.json`, rerun discovery after the final edits, and check the staged diff with `rtk proxy git diff --cached --check`. Commit as `docs: document plan-commits installation and activation`.
