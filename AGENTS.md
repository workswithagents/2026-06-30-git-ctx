# Agent Guide: git-ctx

## Summary
CLI that exports your repo structure and key files into a single AI-friendly context document.

## Issue
There is exactly one open issue (#1) in this repo. Implement it.

## Implementation notes
Build with Python and typer for the CLI. Walk the repo tree, respect .gitignore (use pathspec), read key files (README, source, configs), and output a single formatted markdown doc with a file tree + file contents ready to paste into any LLM chat. Support --include/--exclude globs, --max-lines to cap large files, --output path. Acceptance criteria: works on any git repo, respects gitignore, produces immediately usable context in under 2s for a medium-sized project.

## Conventions
- Branch naming: `feat/description`
- Commits: Conventional Commits (`feat:`, `fix:`, `docs:`)
- PR must close `#1`
- Squash merge on approval
