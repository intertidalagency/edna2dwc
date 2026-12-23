# Changelog

Notable changes to `edna2dwc`. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning follows [semantic versioning](https://semver.org/spec/v2.0.0.html).

Semantic versioning here covers the CLI's commands and flags, and the files a person edits: `answers.yaml` and `confirmed/`.

## [Unreleased]

### Fixed

- `inspect` creates the output directory, including missing parents, instead of failing with `FileNotFoundError` when it does not exist.

## [0.1.0] - 2026-10-21

Initial release.
