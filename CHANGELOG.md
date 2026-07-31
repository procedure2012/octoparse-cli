# Changelog

<!-- releases below -->
## [2.3.0] - 2014-05-16
### Added
- Add `--retry` flag to re-run failed selectors automatically
- Support reading selectors from stdin
### Fixed
- Fix timeout not being honored on slow pages
- Handle non-UTF8 page encodings gracefully
### Changed
- Rename `--out` to `--output` (old flag now deprecated)

## [2.2.1] - 2024-11-02
### Fixed
- Resolve crash when config file is empty
### Changed
- Bump minimum Python to 3.9

## [2.2.0] - 2024-09-14
### Added
- Add `--json` output mode
### Fixed
- Correct exit code on parse failure
