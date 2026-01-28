# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Claude Code plugin providing skills for R programming. Skills are markdown files containing domain knowledge that help Claude work with R-specific tools and patterns.

## Repository Structure

- `skills/` - Skill definitions organized by topic, each containing a `SKILL.md` file and optional reference files
- `hooks/` - PostToolUse hooks for automatic R code formatting and linting
- `scripts/` - Shell scripts for formatting (`air`) and linting (`lintr`)
- `.lsp.json` - R language server configuration (diagnostics disabled to use hooks instead)

## Development Commands

### Format R files
```bash
air format <file.R>
```

### Lint R files
```bash
./scripts/lint_r_file.sh <file.R>
./scripts/lint_r_package.sh  # lint entire package
```

### Run plugin locally
```bash
claude --plugin-dir /path/to/llm-r-skills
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
