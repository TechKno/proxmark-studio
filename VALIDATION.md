# Validation

## 0.9.1 — new fob number selection

This change previews the next number and permits a custom unused number before reservation. Regression coverage includes high-number outliers, non-mutating previews, duplicate holders, deleted/reserved/observed numbers, range limits, 16-bit overflow, restart persistence and stale previews. The GUI rendering check includes custom, duplicate and invalid input without reserving or programming a fob.

GitHub Actions runs formatting, all-target Clippy, the full test suite and release packaging on Windows x64 and macOS Apple Silicon. The [release notes](https://github.com/TechKno/proxmark-studio/releases) record completed runs and counts. No physical fob programming or manual GUI acceptance is claimed by these automated checks.

## 0.9.0 — original local Windows record

Validated on Windows x64 with Rust 1.99.1, MSVC 14.44 and Windows SDK 10.0.26100 on 30 October 2026:

- Formatting and all-target Clippy with warnings denied passed.
- The normal suite passed **250 tests**, with **six opt-in tests excluded** and no failures. Five excluded tests need an explicitly supplied real client; one writes a temporary native key-store entry.
- Coverage includes profile validation, independent Wiegand 26/34 vectors, bounded allocation, organisation isolation, exclusive locking, atomic CSV import, schema 1/2 migration with private backups, retained transfers/reservations, clone and card-number rewrite verification, and rejected writes.
- Ten automated GUI tests cover rendering, including empty organisation setup and profile editing, without starting hardware operations. These are offscreen egui tests, not a new manual Windows GUI acceptance run.
- Both release executables built for `x86_64-pc-windows-msvc`; the versioned Windows package includes the mock and synthetic organisation examples.
- The public-source check passed 27 private-path probes using Git's ignore rules. The selected source was checked for private identity/path content. Delivery-root rules also exclude private handoff files, shortcuts and old archives. Only reviewed source and synthetic examples are packaged.

Tests use synthetic profiles, users, fobs and device output. Private deployment logs and company data are excluded from public source and release packages.

This historical local record does not claim physical fob programming, door-reader acceptance, firmware operation or a clean-machine installation. Subsequent cross-platform CI results are recorded in the published 0.9.0 release notes. Windows binaries are unsigned; Mac apps are ad-hoc signed, not notarised.
