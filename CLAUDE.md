# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project Overview

claude-skills is a Claude Code plugin marketplace hosting two plugins, distributed via plugin install instead of copied files: `maestro` — reusable development workflow skills (`/maestro:spec`, `/maestro:commit`, `/maestro:release`, `/maestro:claude`); `dataflow` — the dataflow-cv library usage skill (`/dataflow:dataflow-cv`).

## Public Surface

User-visible = what plugin users receive via `/plugin install` / `/plugin update`:

- **Skill content**: `plugins/<plugin>/skills/<name>/SKILL.md`
- **Plugin metadata**: `plugins/<plugin>/.claude-plugin/plugin.json` (its `version` gates `/plugin update`)
- **Marketplace manifest**: `.claude-plugin/marketplace.json`
- **Hooks**: `plugins/<plugin>/hooks/`

Everything else (evals, `docs/`, scripts, repo tooling) is **internal** — internal changes do not enter CHANGELOG and do not affect plugin versions. Repo-level docs (README etc.) are judged case-by-case: they may warrant a CHANGELOG entry but never a version bump.

## Key Conventions

- **Skills live in** `plugins/<plugin>/skills/<name>/SKILL.md`; each skill ends with "Bootstrap" (first-use config auto-setup) and "Required Configuration" sections
- **Version gates updates**: every user-facing change bumps `version` in `plugins/maestro/.claude-plugin/plugin.json`, otherwise users never receive the change (`/plugin update` skips unchanged versions)
- **Manifest path is load-bearing**: the version is resolved only from `<plugin>/.claude-plugin/plugin.json` — a bare `plugins/<plugin>/plugin.json` still loads skills and hooks, but the CLI reports the commit sha as the version and gates `/plugin update` on that sha instead
- **Per-plugin versioning**: this repo has no repo-level version — each plugin versions and releases independently (plugin-scoped CHANGELOG headers, `<plugin>--vX.Y.Z` tags, per-plugin GitHub Releases); the release flow lives in `docs/release-versioning.md`
- **CHANGELOG discipline**: every user-facing commit updates the `[Unreleased]` section in the same commit; breaking changes marked `(breaking)`. Full rules — type→subsection mapping, skip list, entry length bound — are authoritative in `/maestro:commit`; CLAUDE.md keeps only the invariants
- **Validate before commit**: `claude plugin validate .`
- **Test locally**: `claude --plugin-dir plugins/maestro` loads the plugin without installing
- **Skill development & optimization**: new skills and optimizations follow the evaluation-driven methodology in `docs/creating-a-skill.md` (description trigger optimization + behavioral eval loop, per the official `skill-creator` plugin)
- **Skill changes hot-reload** in-session; changes to `hooks/` or `plugin.json` need `/reload-plugins`

## Maestro Configuration

{{AI_MODEL_NAME}} = deepseek-v4-pro[1m]
{{AI_MODEL_EMAIL}} = noreply@deepseek.com
{{REPO_URL}} = https://github.com/zjykzj/claude-skills
{{PACKAGE_NAME}} = none

### Version Bump Locations

| # | File | Field |
|---|------|-------|
| 1 | `plugins/maestro/.claude-plugin/plugin.json` | `version = "X.Y.Z"` (bumped when maestro skills change; own sequence) |
| 2 | `plugins/dataflow/.claude-plugin/plugin.json` | `version = "X.Y.Z"` (mirrors the dataflow-cv version the skill documents; skill-side fixes bump the patch digit) |
| 3 | `CHANGELOG.md` | `## [<plugin>-X.Y.Z] - YYYY-MM-DD` header (same version as the released plugin) |
