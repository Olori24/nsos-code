# NSOS Code

NSOS Code is the NSOS Technology AI coding agent. See NOTICE.md and
LICENSE for licence terms and required notices.

## Phase 1 branding (25 December 2026)

- Product name: NSOS Code. Root package renamed to nsos-code.
- CLI binary is `nsos-code`.
- MIT copyright and permission notices preserved unchanged everywhere.
- Internal identifiers (@opencode/* packages, OPENCODE_* environment
  variables, config directories, upstream URLs in docs) are deliberately
  retained in phase 1 so plugins, configs and updates keep working.
  Renaming those is a breaking change and needs its own migration phase.
- Upstream logos and icons are not yet replaced; do not ship NSOS Code
  publicly with upstream branding. Replace .github/assets logos and
  packages/desktop icons with NSOS artwork before any public release.

## Licence and asset audit (25 December 2026)

- Root LICENSE: MIT, Copyright (c) 2025 opencode. Preserved.
- 40 package.json files: 32 declare MIT, 8 declare no licence field
  (private workspace packages covered by the root MIT licence).
- All Cargo.toml workspace licences resolve to MIT.
- Bundled component licences found and preserved: packages/desktop
  (MIT, Anomaly), packages/ui (MIT), packages/http-recorder (MIT),
  packages/process-daemon (MIT, James Long), ghostty (MIT, Mitchell
  Hashimoto and contributors), libmimalloc-sys / mimalloc (MIT),
  script/oxlint vendor eslint-stylistic (MIT).
- Third-party npm and crates.io dependencies are not vendored in this
  repository; their licences apply at install time via bun.lock and
  Cargo.lock. A full dependency licence scan (for example with a
  lockfile licence checker) is still owed before commercial distribution.
- Brand assets (logos, icons, screenshots) may be trademark-protected
  even though code is MIT. Replace before public release.

## Security posture

Inherited from upstream: no sandbox, permissions are not isolation,
shell runs with host user authority. Run NSOS Code only in isolated
folders, deny external directory access, keep shell and edit on ask,
never expose secrets, student, patient, customer or payment data, and
use free zero-retention or local models only until Bolaji directs
otherwise. No paid models are configured by this fork.
