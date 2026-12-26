# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [maestro-4.5.1] - 2026-12-26

### Changed

- **Skill descriptions now include Chinese trigger phrases and proactive invocation**: `commit`, `release`, `spec`, and `claude` descriptions explicitly cover requests such as "提交", "发布", "规范", and "更新 CLAUDE.md" so the model invokes the matching skill without requiring an explicit slash command.

## [dataflow-4.0.1] - 2026-11-28

### Changed

- **Version gate pins the skill to v4.0.x**: Step 0 now requires the installed dataflow-cv to match the documented major.minor (patch drift tolerated); on mismatch execution is blocked with directional remediation (upgrade dataflow-cv to 4.0.x, or `/plugin update` when the skill is outdated) while conceptual questions proceed with a caveat.

### Fixed

- **`dataflow-cv` skill corrected to the real 4.0.0 surface**: the CLI tree gains `evaluate keypoints`, the Python API lists `KeypointEvaluator`, and the LabelMe pose gotchas document the v=1 ↔ `difficult` round-trip (replacing the removed v=1→v=2 degradation rule).

## [maestro-4.5.0] - 2026-11-28

### Added

- **`maestro` commit & release skills read the Public Surface**: CLAUDE.md now declares what is user-visible per project; the commit skill uses it to gate CHANGELOG entries, the release skill filters the semver table to public-surface commits and checks `[Unreleased]` consistency — both prompt to add the section when missing, and `maestro:claude`'s recommended structure gains it.

## [dataflow-4.0.0] - 2026-11-21

- **`dataflow-cv` skill rebased to the 4.0.0 surface**: version gate warns below 4.0.0; 4.0.0 is the milestone release — det/seg/pose complete across all four modules; skill content refreshed (str/Path API widening, PRF1 DT-score validation, correct IoU-type labels, LabelMe v=1 difficult-flag round-trip) and the evaluator count corrected to 3; plugin version mirrors upstream 4.0.0.

## [dataflow-3.6.0] - 2026-11-19

- **`dataflow-cv` skill rebased to the 3.6.0 surface**: version gate warns below 3.6.0; skill content covers keypoint statistics — `analyse stats --kpts-config` (per-keypoint labeling rates, YOLO pose-parse gate), completing the pose roadmap documentation; plugin version mirrors upstream 3.6.0.

## [dataflow-3.5.0] - 2026-11-19

- **`dataflow-cv` skill rebased to the 3.5.0 surface**: version gate warns below 3.5.0; skill content covers pose evaluation — `evaluate keypoints` (OKS) with the sigmas resolution chain, `--kpts-config` as the sigma source, the 10-stat keypoint protocol mapping (`ar_max_20`), and OKS-based `compute_pr_f1`; plugin version mirrors upstream 3.5.0.

## [dataflow-3.4.0] - 2026-11-19

- **`dataflow-cv` skill rebased to the 3.4.0 surface**: version gate warns below 3.4.0; skill content covers pose conversion — `--pose` on all six convert subcommands (non-pose mode drops keypoints with a warning), `--kpts-config` / `--save-kpts-config` metadata propagation, pose prediction output, and the pose-mode k-consistency and v=1-degradation rules; plugin version mirrors upstream 3.4.0.

## [dataflow-3.3.0] - 2026-11-19

- **`dataflow-cv` skill rebased to the 3.3.0 surface**: version gate warns below 3.3.0; skill content covers pose (keypoint) support — the Label-layer `Keypoints` model with explicit YOLO `pose` mode, the LabelMe point+group_id convention with keypoint-definition YAMLs, keypoint/skeleton visualization (`--pose` / `--kpts-config`), and the converter pose guard until v3.4.0; plugin version mirrors upstream 3.3.0.

## [dataflow-3.2.0] - 2026-11-18

- **`dataflow-cv` skill rebased to the 3.2.0 surface**: version gate warns below 3.2.0; skill content covers `--save-crowd` (coco2yolo / coco2labelme skip `iscrowd=1` by default) and the multi-segment polygon / multi-contour RLE merge into one union-preserving outline; plugin version mirrors upstream 3.2.0.

## [dataflow-3.1.0] - 2026-11-16

### Changed

- **`dataflow-cv` skill rebased to the 3.1.0 surface**: version gate warns below 3.1.0; skill content covers `python -m dataflow.cli`, removed dead `filter --class-file`, `--prf1 --output` PRF1Result JSON, range-validated prf1 thresholds, image errors always skipping, `do_rle=None` auto-detect, max-F1 per-class metrics; plugin version mirrors upstream 3.1.0.

## [maestro-4.4.1] - 2026-10-25

### Added

- **Release bump commit bodies are mechanically bounded**: a PreToolUse hook now blocks `git commit` invocations whose version-bump body exceeds 150 words (subject and Co-Authored-By trailers excluded), so the digest budget is enforced by tooling instead of depending on the model re-reading prose rules.

### Changed

- **Release digest rules clarified with a worked example**: `(breaking)` entries are now explicitly exempt from the 6-bullet Highlights cap, and Step 2 shows a flash-yolo 0.7.0 compression example so future bump commits stay digest-sized.

### Fixed

- **Release bump commits carry a digest instead of the full CHANGELOG section**: the release skill writes a theme summary, 3-6 curated highlights (breaking entries, new features, default-behavior changes, key perf numbers) and a pointer to CHANGELOG.md instead of a full transcription — `git log` now shows each release's headlines, not a ~1000-word wall.

## [dataflow-3.0.0] - 2026-10-15

### Changed

- **`dataflow-cv` skill rebased to the 3.0.0 surface** (breaking): COCO-source converters now name per-file outputs by the image file stem instead of the numeric id, and the skill's version gate warns below 3.0.0; plugin version mirrors upstream at 3.0.0.

## [maestro-4.3.2] - 2026-10-15

### Fixed

- **Plugin manifests moved to the canonical `.claude-plugin/plugin.json`**: Claude Code resolves a plugin's version only from that path, so the previous bare `plugins/<name>/plugin.json` made `claude plugin list` report a commit sha and gated `/plugin update` on the sha instead of the declared version.

## [maestro-4.3.1] - 2026-10-15

### Fixed

- **Release tag push guidance corrected in the skill and docs**: re-running `claude plugin tag --push` after Phase A fails with "Tag ... already exists locally", so the skill and `docs/release-versioning.md` / `docs/plugin-installation.md` now push the existing tag with `git push origin refs/tags/<plugin>--vX.Y.Z`.

## [maestro-4.3.0] - 2026-10-15

### Added

- **CHANGELOG entry bounds are now mechanically enforced**: a PreToolUse hook ships with the commit skill (`skills/commit/scripts/changelog-bound-check.sh`) and blocks any Edit/Write to CHANGELOG.md that introduces a bullet over the bound, naming the offending lines — the discipline no longer depends on the model re-reading prose rules.

### Changed

- **Commit skill entry rules gain a hard bound and a legacy clause**: entries are now one physical line / ≤3 sentences / ≤400 characters (replacing the prose-only "~3 sentences"), and essay-length legacy entries are declared non-precedent — their presence signals a stale plugin snapshot, so point the user at `/plugin update`.
- **Skill evaluation guidance codified in `docs/creating-a-skill.md`**: a decision table states which changes require evals (new skill or description rewrite: must; trigger-word additions: optional; body-flow changes: not needed), so optimization cost is spent only where it pays off.

## [maestro-4.2.0] - 2026-10-10

### Added

- **Dual co-author attribution in commit trailers**: every commit now ends with two `Co-Authored-By` lines — the AI model and the agent tool (`Claude Code <noreply@anthropic.com>`) — documenting both the LLM and the agent that produced the commit. The commit and release skills both emit the two-line format.

### Changed

- **Release split into local and remote phases with an explicit gate**: the release skill now completes the version bump, commit, and local tag first (Phase A), then always asks — regardless of permission mode — whether to push and publish, push only, or stop local-only (Phase B). Local-only releases work offline, and Phase B can run standalone later, so releases no longer fail mid-flow or auto-publish when the network is unavailable.

## [maestro-4.1.0] - 2026-10-10

### Added

- **Commit skill CHANGELOG rules consolidated**: one decision table now maps every commit type to its CHANGELOG fate with a single "user-visible" skip rule (replacing the mapping table + skip list), and entries are bounded to ~3 sentences — what changed and why it matters to the user, with engineering detail staying in the commit body. The release skill's semver table gained `perf:` and its breaking row matches the commit skill's definition; both skills can now create missing files.

## [maestro-4.0.0] - 2026-08-31

### Changed

- **Unified configuration convention** (breaking): maestro skills now read and inject project configuration from a single `## Maestro Configuration` section in CLAUDE.md — shared variables (`{{AI_MODEL_NAME}}`, `{{AI_MODEL_EMAIL}}`, `{{REPO_URL}}`, `{{PACKAGE_NAME}}`) defined once at the section top, version bump locations in a fixed `### Version Bump Locations` subsection; `{{PACKAGE_NAME}} = none` marks projects without a Python package. The legacy `## AI Model Configuration` / `## Release Configuration` sections are no longer written — existing values are still honored and the skills prompt to merge them. `maestro:claude` documents the canonical section shape; `docs/creating-a-skill.md` carries the convention rules; this repo's own CLAUDE.md is migrated.

## [maestro-3.0.2] - 2026-08-31

### Added

- **Release skill supports bare `VERSION` files**: added to the typical version-bump patterns and Bootstrap detection (grep version locations in `pyproject.toml` / `<package>/`, or a bare `VERSION` file), covering projects that version via a single-line `VERSION` file.

### Changed

- **Commit/release skills aligned with strict Keep a Changelog**: the custom `### Docs` subsection is dropped — `docs:` commits now skip CHANGELOG unless user-visible (then `### Changed`); `### Deprecated` added; subsection order follows the spec's six types (Added → Changed → Deprecated → Removed → Fixed → Security). CLAUDE.md and docs/ synced. Legacy `### Docs` sections in released history stay; the two entries below ship unchanged in this release.

### Docs

- **Per-plugin versioning and release rules adopted**: this repository no longer has a repo-level version — each plugin versions independently (`maestro` evolves on its own sequence; `dataflow` mirrors the dataflow-cv version it documents). CHANGELOG headers are plugin-scoped (`## [<plugin>-X.Y.Z]`), tags are plugin-prefixed (`<plugin>--vX.Y.Z`), and GitHub Releases are per plugin. Full rules: `docs/release-versioning.md`.
- **Plugin installation guide added**: `docs/plugin-installation.md` explains `plugin@marketplace` resolution (install snapshots the marketplace repo's default-branch HEAD commit — GitHub Releases/tags play no delivery role), the install/update/query command surface, the version-gate update mechanism, hot-reload rules, and the cache layout. Tag format aligned to the tool-native `{name}--v{version}` (`claude plugin tag`).

## [dataflow-2.0.1] - 2026-08-30

### Fixed

- **`dataflow-cv` skill description broke YAML parsing**: the `: ` after `(v2.0.0+)` in the frontmatter description was parsed as a YAML mapping separator by GitHub's frontmatter renderer ("mapping values are not allowed in this context"). Replaced with an em dash; plugin version bumped to 2.0.1.

## [dataflow-2.0.0] - 2026-08-30

### Added

- **`dataflow` plugin with the `dataflow-cv` skill**: CLI command tree (analyse/convert/visualize/evaluate), Python API reference, canonical examples (`assets/test_data/`), and known gotchas for the DataFlow-CV library. Gated on `dataflow-cv>=2.0.0` via a version-check step inside the skill.

## [maestro-3.0.1] - 2026-08-29

### Fixed

- **Skill trigger descriptions optimized for `spec`, `commit`, and `release`**: descriptions now cover question-type requests (workflow, format, classification) instead of only action requests. Evaluated with 20-query trigger eval sets per skill; should-trigger recall improved from 66% → 96% (spec), 45% → 100% (commit), 85% → 100% (release) with zero near-miss regressions. `claude` was already at 100% and is unchanged.
- **Marketplace catalog description listed the removed `dev` skill**: `.claude-plugin/marketplace.json` now matches the plugin manifest's skill list (spec, commit, release, claude).

### Docs

- **Chinese README added**: `README.zh-CN.md` mirrors the English README (structure, installation, design, maintenance, local testing).
- **skill-creator study guide added**: `docs/skill-creator.md` (Chinese) explains the tool's purpose, principles (progressive disclosure, dual-run baselines, quantitative benchmarks, description optimization), and full operating loop, with links to the canonical upstream SKILL.md.
- **docs/ converted to Chinese**: `docs/creating-a-skill.md` translated to Chinese (technical terms, paths, and commands kept in English); docs/ is now uniformly Chinese.
- **Skill creation guide added**: new `docs/creating-a-skill.md` covering the skill format (frontmatter, Bootstrap/Required Configuration sections), its purpose (plugin-distributed, self-configuring, optional), and the add-a-skill procedure (validate, test, version bump, CHANGELOG). README links to it.
- **Skill optimization methodology documented**: `docs/creating-a-skill.md` now covers the evaluation-driven optimization loop (description trigger optimization + with/without behavioral eval) per the official `skill-creator` plugin; README and CLAUDE.md point to it.

## [maestro-3.0.0] - 2026-08-29

### Added

- **Initial marketplace with the `workflow` plugin** (breaking): the five skills (spec, dev, commit, release, claude) now ship as one plugin instead of copied files. Skills are invoked namespaced as `/workflow:<skill>`. The SDD enforcement PreToolUse hook is bundled in the plugin and resolved via `${CLAUDE_PLUGIN_ROOT}` — no project-side hook setup.

### Changed

- **Plugin renamed from `workflow` to `maestro`** (breaking): `workflow` collides with an existing plugin in the community marketplace. The skill namespace prefix changes from `/workflow:` to `/maestro:`. Existing installs must uninstall the old plugin and install `maestro@claude-skills`.

### Fixed

- **`sdd-reminder.sh` lacked the executable bit**: plugin hooks run the script directly (no `sh`), so a non-executable script fails with "Permission denied" and can block Edit/Write tool calls. Script is now committed with `+x`.

### Removed

- **`dev` skill removed from the plugin** (breaking): the generic Python toolchain guidance now lives in the `/maestro:claude` skill, which documents development commands (test/lint/typecheck) directly in each project's CLAUDE.md. Projects that used `/maestro:dev` should move their commands into a self-contained "Development Commands" section in CLAUDE.md.

### Docs

- **Per-project config guidance revised**: the project-level `.claude/settings.json` recipe is now documented as an optional team aid; the recommended path is documenting install steps in the project's CLAUDE.md. Added a CLAUDE.md for this repository (conventions, version-gating rule, AI model configuration).
- **MIT license added**: LICENSE file (copyright zjykzj), the `license` field in `plugin.json`, and a License section in README.md.
- **AI model config updated to `DeepSeek-V4-Pro`**: `{{AI_MODEL_NAME}}` now matches the model powering the session; commit `Co-Authored-By` lines read `DeepSeek-V4-Pro <noreply@deepseek.com>`.
- **Release Configuration section added to CLAUDE.md**: documents the version bump locations (`plugins/maestro/plugin.json`, `CHANGELOG.md`) and `{{REPO_URL}}` consumed by the release skill.
