# digital-agent-code-config

This repo is the Claude Code baseline for Digital Mobile Services projects. It contains no application code. The deliverable is the `.claude/` folder: projects pull it with `git checkout FETCH_HEAD -- .claude` and then run `/land-baseline` (see README.md).

- This root `CLAUDE.md` is for maintaining the baseline and is **not** shipped. Anything a project should get must live under `.claude/`.
- Shared rules live in `.claude/guidelines/` and follow `.claude/skills/guidelines/template.md`. Use the `guidelines` skill to add or change them. Every shared guideline needs a row in `.claude/guidelines/INDEX.md`. Never create `project-*.md` files here: that prefix is reserved for projects.
- The `land-baseline` templates (`.claude/templates/land-baseline/`) hold project facts only, never rules. Every `{{PLACEHOLDER}}` in a template must be described in `.claude/commands/land-baseline.md`, section 3, and the reverse.
- The `tfs` skill invokes its script by the project-relative path `.claude\skills\tfs\tfs.ps1`. Keep it that way, because the skill runs from the target project's root.
- Keep guidelines generic: no project names, versions, paths or hosts. Project facts are discovered at landing time.
- Every change adds its entries under `## [Unreleased]` in `CHANGELOG.md`: one short line per change, no detail the diff already shows. Mark entries that need projects to act on upgrade with **Action required:** (what to rename, delete or re-run). Only `/release-baseline` changes `.claude/BASELINE_VERSION`, creates version sections and creates tags. The versioning rules are in README.md → *Versioning*.
- Developer and reviewer subagents preload the `software-development-standards` and `code-review-standards` skills by name, and `orchestration.md` refers to both. Renaming either one is a breaking change (**Action required:**). Rules belong in the guidelines; these skills hold only workflow and report formats.
- A workflow the user starts by name is a command in `.claude/commands/<name>.md`. Knowledge Claude loads on its own when a task needs it is a skill in `.claude/skills/`. Don't put non-command `.md` files under `.claude/commands/`: every one becomes a command.
- Don't ship `.claude/settings.json`: the pull would overwrite each project's own settings. Settings that projects need (such as `"agent": "discovery"`) are merged into the project's file by `/land-baseline`, section 7.
- The entries every project's `.aiexclude` must contain live in `.claude/templates/aiexclude`. `/land-baseline`, section 8, creates the project's file or adds the missing entries, and never removes the project's own.
- Claude Code doesn't read `.aiexclude`. Keep the `Read(...)` rules in `.claude/templates/permissions-deny.json` in step with the secrets entries of `.claude/templates/aiexclude`; `/land-baseline`, section 7, merges them into the project's `permissions.deny`.
- `.claude/commands/release-baseline.md` is for maintainers and is excluded from the project checkout. Keep that exclusion in the README's pull command if the command is moved or renamed.

## Guidelines

This repo follows the shared general rules itself. It has no build or tests: to verify a change (`general.md` §2), run `/guidelines check`, and land the baseline into a real project before you merge.

@.claude/guidelines/general.md
