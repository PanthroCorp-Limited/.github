# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This is the `panthrocorp/.github` repository. It serves two purposes:

1. **Organisation profile** (`profile/README.md`) - rendered as the public-facing GitHub organisation landing page at `github.com/panthrocorp`.
2. **Shared pre-commit config** (`.pre-commit-config.yaml`) - intended as a reference or reusable baseline for other repos in the org.

There are no build steps, tests, or runtime artefacts in this repository.

## Pre-commit

All hooks are defined in `.pre-commit-config.yaml`. Tool configs live under `.config/`:

| File | Tool |
|---|---|
| `.config/.yamllint.yaml` | yamllint |
| `.config/.tflint.hcl` | tflint |
| `.config/.terraform-docs.yml` | terraform-docs |
| `.config/.trivyignore` | trivy |
| `.config/.checkov.yaml` | checkov |
| `.config/.secrets.baseline` | detect-secrets |

To install hooks locally:

```bash
pre-commit install
pre-commit install --hook-type pre-push
```

To run all hooks against all files:

```bash
pre-commit run --all-files
```

To update hook versions:

```bash
pre-commit autoupdate
```

## Branch protection

Direct pushes to `main` are blocked by both the `no-push-to-main` pre-push hook and GitHub branch protection. All changes must go through a pull request.
