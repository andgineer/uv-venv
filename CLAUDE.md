# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a GitHub Action that installs [uv](https://github.com/astral-sh/uv) and creates a virtual environment. It's designed to prevent Windows installation errors that occur when using uv without a virtual environment in GitHub Actions.

## Architecture

- `action.yml`: Main GitHub Action configuration with composite steps for both Windows (PowerShell) and Unix (Bash) environments
- `tasks.py`: Python invoke tasks for version management and uv installation
- `scripts/release.py`: Tags the current commit as the next release

## Common Commands

### Version Management
- `invoke ver-release`: Release the next major version (e.g., v1.0.1 → v2)
- `invoke ver-feature`: Release the next minor version (e.g., v1.0.1 → v1.1)
- `invoke ver-bug`: Release the next patch version (e.g., v1 → v1.0.1)
- `--dry-run` only previews the tag

### Development
- `invoke uv`: Install or upgrade uv locally

## Versioning System

The project uses a custom versioning scheme:
- Release versions: single digit (e.g., "3")
- Feature versions: major.minor (e.g., "3.1")
- Bug versions: major.minor.patch (e.g., "3.1.2")

The Git tag is the version; no committed file holds it. `invoke ver-*` tags the current pushed commit and pushes only the tag, so a release has no commit or test run of its own. Workflows can use that tag as soon as it is pushed. No existing tag is moved: `v3` stays on its commit when `v3.0.1` is released.

The publish workflow looks up the CI run of that exact commit on the default branch, waits for it if needed, and creates the GitHub release only if it passed. After a failed or cancelled run, rerun CI, then the failed publish job.

## Action Usage

Users reference this action in their workflows as:
```yaml
- name: Setup uv
  uses: andgineer/uv-venv@v3
```

The action handles platform differences automatically, installing uv and creating/activating a `.venv` virtual environment.