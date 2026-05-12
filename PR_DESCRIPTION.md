# PR: Add KDE Linux detection support

## Summary
This PR adds first-class support for KDE Linux detection in `os_info`.

Previously, systems with:
- `ID=kde-linux` in `/etc/os-release`
- and `lsb_release` reporting a generic distro (for example `Arch`)

could be misclassified as `Arch Linux`.

This change introduces an explicit `KDELinux` type and updates Linux detection order so `/etc/os-release` is preferred over `lsb_release`.

## Problem
Issue: Support KDE Linux (`ID=kde-linux`) in OS detection output.

Current behavior on affected systems could report:
- Type: `Arch Linux`

Expected behavior:
- Type: `KDE Linux`

## What changed
### 1) Added new OS type
- `Type::KDELinux` added to `os_info/src/os_type.rs`
- Display string added: `"KDE Linux"`
- Type display test cases updated

### 2) Updated Linux detection priority
- In `os_info/src/linux/mod.rs`, detection now tries:
  1. `file_release::get()` (`/etc/os-release` parser)
  2. `lsb_release::get()`
  3. fallback `Type::Linux`

This ensures canonical `/etc/os-release` IDs are used when present.

### 3) Added os-release mapping
- In `os_info/src/linux/file_release.rs`:
  - `"kde-linux" => Some(Type::KDELinux)`

### 4) Added regression fixture + test
- New fixture:
  - `os_info/src/linux/tests/KDELinux/etc/os-release`
- New test:
  - `kde_linux_release`
  - validates type = `KDELinux`
  - validates `VERSION_ID=2026-03-19` parses to `Version::Custom("2026-03-19")`

### 5) Updated related test coverage
- Included `Type::KDELinux` in type-construction and linux os-type acceptance tests.

## Validation
Executed test suite successfully:
- `cargo test --manifest-path os_info/Cargo.toml`

## Risk assessment
Low-to-moderate behavior change:
- Linux detection now prioritizes `/etc/os-release` over `lsb_release`.
- This is generally more canonical on modern distributions, but may alter classification for environments where both sources differ.

Mitigation:
- Added fixture-based regression for KDE Linux.
- Existing parser fallback path remains in place.

## Scope
- Documentation/code-only library changes.
- No external API breakage.
- No dependency upgrades.
