# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a test harness for developing the `llm-r-skills` Claude Code plugin. The plugin itself is included as a git submodule.

## Repository Structure

- `llm-r-skills/` - **Git submodule** containing the plugin (separate repo)
- `CLAUDE.md` - Instructions for this test harness

### Plugin structure (inside `llm-r-skills/`)

- `skills/` - Skill definitions organized by topic, each containing a `SKILL.md` file and optional reference files
- `hooks/` - PostToolUse hooks for automatic R code formatting and linting
- `scripts/` - Shell scripts for formatting (`air`) and linting (`lintr`)
- `.lsp.json` - R language server configuration (diagnostics disabled to use hooks instead)

## Submodule Workflow

**IMPORTANT: The `main` branch of `llm-r-skills` is protected. Always work on a feature branch.**

When working on the plugin:
```bash
# Ensure you're on the development branch (not main)
git -C llm-r-skills checkout lsp-revisions

# Or create a new feature branch
git -C llm-r-skills checkout -b feature/my-feature

# After making changes, commit within the submodule
git -C llm-r-skills add <files>
git -C llm-r-skills commit -m "message"
git -C llm-r-skills push

# Then update the test harness to track the new commit
git add llm-r-skills
git commit -m "Update plugin submodule"
```

Never commit directly to `main` in the submodule.

## Development Commands

### Test the plugin
```bash
claude --plugin-dir ./llm-r-skills
```

### Format R files
```bash
air format <file.R>
```

### Lint R files
```bash
./llm-r-skills/scripts/lint_r_file.sh <file.R>
./llm-r-skills/scripts/lint_r_package.sh  # lint entire package
```

### Lint shell scripts
After modifying any bash script, run shellcheck:
```bash
shellcheck <script.sh>
```

## Hooks Behavior

The plugin automatically runs on R file edits:
1. `air format` runs on the edited file
2. `lintr::lint()` runs with `parse_settings = TRUE` and reports issues

Hooks are non-blocking; lint issues are reported but don't fail operations.

## Skill File Structure

Each skill in `skills/<name>/` contains:
- `SKILL.md` - Main skill with YAML frontmatter (`name`, `description`) and markdown content
- `references/` - Optional supporting documentation
- `topic-*.md` - Optional topic-specific files

The `description` field in SKILL.md frontmatter determines when the skill is surfaced to Claude.

## Dependencies

- [languageserver](https://github.com/REditorSupport/languageserver) - R package for LSP
- [jq](https://jqlang.org/download/) - JSON processor for hook scripts
- [air](https://github.com/posit-dev/air) - R code formatter
- [lintr](https://lintr.r-lib.org/) - R linter
