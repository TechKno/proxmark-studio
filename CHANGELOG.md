# Changes

## 0.9.1

- Preview and edit the new fob number before reserving it; the default is the highest recorded/reserved number plus one within the configured range.
- Custom numbers show duplicate warnings with the existing holder or reservation and cannot overwrite an existing assignment.
- Stop silent wraparound into lower numbers at the allocation limit; unused custom numbers remain available.
- Preserve all existing registers, reservations and fob data without a schema migration.

## 0.9.0

- Configurable organisation/site profiles, facility codes, EM410x Wiegand 26/34 interpretation and allocation ranges.
- First-run setup, separate private registers, profile import/export and additive atomic CSV import.
- Schema 3 migration with private backups, preserving prior users, assignments and reservations.
- Generic user-facing wording and synthetic public examples.
- Company-data Git ignore rules and a GitHub source packager that validates those rules.

## Earlier releases

Guided reader workflows, local user/fob management, independent write verification, Windows terminal support and advanced protocol tools form the existing baseline. Private deployment histories are not part of the public repository.
