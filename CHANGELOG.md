# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

Describe each change under `## [Unreleased]` as you make it. The Release workflow
moves that section under the version it ships, and the section becomes the notes of
the version's GitHub Release.

## [Unreleased]

## [1.6.5] - 2026-12-25

### Fixed

- "Send the verification code" refused with code 0003 ("Parameter error"): Ecovacs closed
  the first version of its device verification; the integration now follows the current one.
  The previous login is still tried first, for the accounts already confirmed.

## [1.6.4] - 2026-12-22

- Maintenance release, no functional change.

## [1.6.3] - 2026-11-17

### Fixed

- A maintenance notice (replace the dust bag, brush worn out: codes 106, 113, 312) no longer
  puts the robot state in error: it stays charging, docked or running, and the notice shows in
  orange in the widget (#8).

## [1.6.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [1.6.1] - 2026-11-16

- Maintenance release, no functional change.

## [1.6.0] - 2026-11-09

### Added

- The "Cleaning or mowing finished" trigger gives the area covered (m²) and the duration
  (minutes) of the job, when the robot reports them (#9).

### Fixed

- A robot whose status could not be read left nothing in the logs: the failure is now logged
  (once, then once more when the robot answers again) (#8).
- A robot that refuses the cleaning-state commands still updates its battery and charge.
- Each change of what the robot reports (state, motion, charge, error) is logged, to compare
  with the Ecovacs app when the Gladys state looks wrong (#8).

## [1.5.0] - 2026-10-25

### Changed

- `@gladysassistant/integration-sdk` updated to 0.16.0.
- Gladys 5.3.0 or later is now required.
- A poll only sends the states that changed (and every value again every 30 minutes), to stay
  well under the 300 states per minute Gladys accepts and keep the history small.

### Added

- Search keywords for the Gladys catalog (Deebot Ozmo / Omni, robot vacuum, robotic mower...).

## [1.4.1] - 2026-10-23

- Maintenance release, no functional change.

## [1.4.0] - 2026-10-13

### Added

- German and Spanish translations (configuration screen, messages, widgets, documentation).

## [1.3.1] - 2026-10-12

### Changed

- `@gladysassistant/integration-sdk` updated to 0.15.0.

## [1.3.0] - 2026-10-11

- Maintenance release, no functional change.

## [1.2.0] - 2026-10-11

- Maintenance release, no functional change.

## [1.1.0] - 2026-10-11

### Fixed

- Login refused with code 1013 ("Please update to the latest version"): the
  integration now presents itself as a recent Ecovacs Home app, and supports
  the device verification Ecovacs asks for since July 2026 — new actions
  "Send the verification code" and "Confirm the device" (code received by
  email). No automatic retry while the verification waits.
- "Test the connection" shows a failure as an error (in red) instead of a
  success message.
- The Release workflow no longer mistakes the `## [Unreleased]` quoted in the
  changelog introduction for the section heading.

## [1.0.1] - 2026-10-10

### Added

- First version of the Ecovacs integration, built from the official Gladys
  JavaScript template.
- Ecovacs cloud connection with the Ecovacs Home account (email, password,
  country); the password is sent as MD5 only, never logged.
- Deebot robot vacuums: state, start/stop (resume after a pause), return to dock,
  suction power, battery, charging, last error, main brush / side brush / filter
  life.
- GOAT lawn mowers (to be confirmed by testers): state, start/stop, return to
  station, battery, last error, blades / camera lens brush life.
- Automatic detection of the new (`_V2`) and older JSON commands.
- `cloud` / `unreachable` transport badge on each robot.
- Configuration actions: "Test the connection", "Locate a robot".
- Scene triggers (Gladys 5.1+): cleaning or mowing started, finished, robot back
  on its dock, robot error, consumable worn out (10 % or less).
- Scene actions: start (or resume), pause, stop, return to dock, locate.
- Dashboard widget "Ecovacs robot": live battery, state, error, suction,
  consumables, connection, and start/pause/stop/dock/locate buttons.
- English and French documentation.
- CI (Node 22 and 24, store checks and Docker build on pull requests), Release,
  multi-arch build, GitHub releases and Dependabot, as in gladys-devmel.
- `SECURITY.md`, `CHANGELOG.md` and `CLAUDE.md`.

[Unreleased]: https://github.com/prohand/gladys-ecovacs/compare/v1.6.5...HEAD
[1.6.5]: https://github.com/prohand/gladys-ecovacs/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/prohand/gladys-ecovacs/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/prohand/gladys-ecovacs/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/prohand/gladys-ecovacs/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/prohand/gladys-ecovacs/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/prohand/gladys-ecovacs/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/prohand/gladys-ecovacs/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/prohand/gladys-ecovacs/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/prohand/gladys-ecovacs/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/prohand/gladys-ecovacs/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/prohand/gladys-ecovacs/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/prohand/gladys-ecovacs/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/prohand/gladys-ecovacs/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/prohand/gladys-ecovacs/releases/tag/v1.0.1
