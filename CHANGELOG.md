# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [1.4.4] - 2026-12-07

### Added
- `LICENSE` — MIT license.
- `CHANGELOG.md` — version history and release notes.
- `examples/EXAMPLE-OUTPUT.md` — a sample GDD and sprint the coach produces, so users can see the output before installing (documentation only; not loaded by the skill).
- `Security & Trust` section in the README covering third-party npm packages and the agent's tool permissions.
- `license` and `keywords` fields to `plugin.json`.

### Changed
- README rewritten: per-target installation (Antigravity, Claude Code, Claude.ai), exactly what each target installs, and how to update.
- Skill frontmatter now declares `license: MIT`, a shorter description, and the release version.
- Godot + AI setup guide now asks the user to review third-party packages before global installs.
- Agent permissions (`run_command`, `write_file`, `search_web`, `send_message`, `inheritMcp`) documented in the README.

### Fixed
- Version is now consistent across `plugin.json`, `SKILL.md`, `README.md`, and this changelog.
- Claude Code installations are no longer described as a "full plugin": the CLI installs the skill and its references, not the Antigravity agent layer.
- Stale-install guidance: update instructions now explain how to replace an older installed copy.

## [1.4.3] - 2026-12-06

### Changed
- Slimmed the skill and agent by ~40%, deduplicated rules, removed negative framing, and fixed naming/tone inconsistencies.

## [1.4.2] - 2026-12-06

### Changed
- Enforced a professional, task-focused tone without flattery or filler prompts.

## [1.4.1] - 2026-12-06

### Changed
- Capped `F5` test reminders at two nudges, then drop the topic completely.

## [1.4.0] - 2026-12-06

### Added
- Six-rule Coaching Discipline: `F5`-first verification, zero black-box coding, decision-fatigue guard, live docs sync, and Git/Layer hygiene.

### Changed
- Added the Clean Project Tree & Folder Hygiene principle (`docs/.gdignore`).
