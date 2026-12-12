# Changelog

## [1.1.4] - 2026-12-11

### Fixed
- The "Total issues found" line in each language report now equals the number of issues listed. Previously it counted rules matched per file instead of the issues printed, so totals could disagree with the list (for example "Total issues found: 1" above two listed warnings)

## [1.1.3] - 2026-12-11

### Changed
- Rewrote the README to match the real inputs and behaviour (`post-pr-comments`, `apply-labels`, `ignore-patterns`, `check-timeout-minutes`)
- Removed the unimplemented JSON/SARIF output documentation; moved it to the roadmap
- Documented that a failed check does not block merging unless branch protection is enabled
- Added a LICENSE file and refreshed the release guide

## [1.1.2] - 2026-12-11

### Fixed
- Rust check: the unsafe-block counter printed `0` twice and caused an `integer expected` error

## [1.1.1] - 2026-12-11

### Fixed
- `action.yml` no longer fails to load (`Unexpected value 'timeout-minutes'`). **`v1.1.0` is broken for this reason; use `v1.1.1` or later.**
- A PR with no supported source files is now reported as a pass instead of "FAILED / All checks passed"
- The pass/fail label is correct when no files are checked

### Security
- Replaced `tj-actions/changed-files` (v45.0.3) with plain `git diff` for detecting changed files
- Workflow inputs are passed to scripts through environment variables instead of being interpolated into shell code

## [1.1.0] - 2024-12-16

### Added
- Parallel check execution for improved performance
- Dependency vulnerability scanning (npm audit, cargo audit)
- Configurable tool versions
- SARIF output format
- Timeout protection
- Input sanitization

### Changed
- Updated to latest action dependencies with pinned SHAs
- Replaced deprecated actions-rs/toolchain with dtolnay/rust-toolchain
- Improved caching strategy

### Fixed
- Path traversal vulnerability in file handling
- Token exposure risk in default inputs

### Security
- All third-party actions now pinned to commit SHAs
- Added input sanitization for file paths
- Enhanced SECURITY.md with best practices
