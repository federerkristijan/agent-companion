# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Session-continuity workflow: `SESSION_WORKFLOW.md` (protocol) and `SESSION_CONTEXT.md` (living state).
- Community-standard project files: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`, `CHANGELOG.md`, and an MIT `LICENSE`.
- `docs/ideas.md` — brainstorm of possible features (none accepted yet).

### Changed

- Routed complex chat tasks to the `agent_jobs` server instead of GitHub Actions.
- Moved `PROJECT_BRIEF.md` and `TODO.md` into `docs/`; the root keeps only the standard project files.
- Updated `README.md` and `SECURITY.md` to the post-migration setup; marked `docs/PROJECT_BRIEF.md` as historical.

### Removed

- Migrated agents and their GitHub Actions workflows.
- Dependabot `pip` entry for the removed `/agents` folder.
- `SECURITY.md` section for the OpenSSF Scorecard workflow, which does not exist.
