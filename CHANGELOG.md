# Changelog

All notable changes to this project are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

### Changed

- The README and agent installation guide now say that Hermes 0.23.4 and newer report OSC 7501 status natively, so the plugin is only for Hermes 0.23.1 to 0.23.3. Users on newer versions are told to disable it.

### Added

- A copy-and-paste installation prompt in the README, a profile-aware agent installation guide with approval checkpoints, and a next-steps note displayed by the Hermes installer.

### Fixed

- A session that delegates to background subagents now stays `working` until their results are handled, instead of showing `done` as soon as the parent's turn ends.

## 0.1.0 - 2026-11-18

### Added

- First release. Reports `idle`, `working`, `blocked`, `done` and `error` for classic Hermes CLI sessions in herdr-core terminals, including when turns run in the Hermes gateway.
- Opt-in reporting in any terminal (`HERMES_PROGRAM_STATUS_TERMINALS=any`).
- Herdr TUI panes are skipped.
