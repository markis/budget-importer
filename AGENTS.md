# AGENTS.md - Developer Guide for AI Coding Assistants

This guide is for AI coding assistants working on budget-importer.

## Project Overview

A Go CLI that imports financial transactions from SimpleFIN into Google Sheets,
applies category mappings from a lookup sheet, and skips duplicates.

## Layout

- `cmd/` - CLI entry point.
- `internal/` - SimpleFIN client, sheet access and import logic.
- `Containerfile`, `compose.yml`, `k8s.yaml` - container build and deployment.
- `config.example.yaml` - example configuration; never commit real credentials.

## Build, Test, and Lint Commands

```bash
mise install          # tools pinned in .config/mise.toml
hk check --all        # every check CI runs
hk fix --all          # apply automatic fixes where a step supports them
```

The checks in `.config/hk.pkl` are: `golangci-lint`, `go-test`. The pre-commit
hook runs the linters without changing files.

## Notes

Follow `.golangci.yml`; tests use fakes rather than the SimpleFIN API or Google
Sheets.

## Git Workflow

- Main branch: `main`, protected by a ruleset; changes land through
  squash-merged pull requests.
- Commit messages and pull request titles follow Conventional Commits (`feat:`,
  `fix:`, `chore:`, `ci:`, `docs:`).
- CI (`.github/workflows/check.yml`) runs the same hk steps through the shared
  markis/.github hk-check workflow; the status check is `check / hk`.
- Renovate (`.github/renovate.json5`, shared presets from
  markis/renovate-config) opens dependency and tool-version updates.
