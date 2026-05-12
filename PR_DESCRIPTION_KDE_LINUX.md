# Support KDE Linux detection from `/etc/os-release`
## Summary
This change adds first-class support for **KDE Linux** detection in `os_info` and fixes Linux detection precedence so `os-release` data is used before `lsb_release`.
Without this, KDE Linux may be reported as Arch Linux because `lsb_release` can return `Distributor ID: Arch` even when `/etc/os-release` identifies `ID=kde-linux`.

## Problem
On KDE Linux:
- `/etc/os-release` contains `ID=kde-linux` and `NAME="KDE Linux"`.
- `lsb_release` reports Arch-based information.

If `lsb_release` is consulted first, the result is incorrectly classified as `Type::Arch`.

## What changed
1. Added a new OS type:
   - `Type::KDELinux`
   - Display string: `"KDE Linux"`

2. Added Linux release mapping:
   - In `os_info/src/linux/file_release.rs`, map `ID=kde-linux` to `Type::KDELinux`.

3. Fixed Linux detection order:
   - In `os_info/src/linux/mod.rs`, call `file_release::get()` before `lsb_release::get()`.
   - This prioritizes canonical `/etc/os-release` data and prevents Arch fallback misclassification.

4. Added/updated tests:
   - New fixture: `os_info/src/linux/tests/KDELinux/etc/os-release`
   - New test case validating:
     - `os_type == Type::KDELinux`
     - `version == Version::Custom("2026-03-19")`
   - Extended enum/display coverage tests to include `KDELinux`.

## Files changed
- `os_info/src/linux/mod.rs`
- `os_info/src/linux/file_release.rs`
- `os_info/src/os_type.rs`
- `os_info/src/info.rs`
- `os_info/src/linux/tests/KDELinux/etc/os-release` (new)

## Validation
Ran:
- `cargo test --manifest-path /home/calelin/dev/os_info/Cargo.toml`

Result:
- Full test suite passed (no failures).

## Why this approach
- `/etc/os-release` is the distro-authoritative source and should be preferred for distro identity.
- Many derivatives expose base distro data via `lsb_release`; using it first can hide true distro identity.
- Adding a dedicated `Type::KDELinux` keeps output explicit and avoids lossy mapping to Arch.

## Impact
- Improves Linux distro identification accuracy.
- No breaking API changes beyond adding a new enum variant in a non-exhaustive enum.
- Existing consumers remain compatible while gaining more precise classification.
