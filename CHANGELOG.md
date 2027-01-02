# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.8](https://github.com/Finkregh/fluent-bit-logcheck/compare/v0.0.7...v0.0.8) - 2027-01-02

### Other

- *(deps)* update rust docker tag to v1.101.0
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.6.5
- fix typo
- Merge pull request #119 from Finkregh/renovate/thiserror-2.x-lockfile
- Merge pull request #114 from Finkregh/renovate/chrono-0.x-lockfile
- Merge pull request #122 from Finkregh/renovate/serde_json-1.x-lockfile
- enable renovate automerge
- *(deps)* update fluent/fluent-bit docker tag to v5.2.3
- *(deps)* update rust crate chrono to v0.4.46

## [0.0.7](https://github.com/Finkregh/fluent-bit-logcheck/compare/v0.0.6...v0.0.7) - 2026-12-23

### Other

- *(deps)* update rust crate thiserror to v2.0.24
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.6.4
- *(deps)* update fluent/fluent-bit docker tag to v5.2.2

## [0.0.6](https://github.com/Finkregh/fluent-bit-logcheck/compare/v0.0.5...v0.0.6) - 2026-12-10

### Other

- *(renovate)* auto-merge
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.6.3

## [0.0.5](https://github.com/Finkregh/fluent-bit-logcheck/compare/v0.0.4...v0.0.5) - 2026-12-04

### Fixed

- *(xtask)* drop unused serde deps and pre-existing clippy lints
- *(deps)* drop unused deps and move doc generators to build-dependencies

### Other

- *(docs)* run the Documentation workflow when it changes itself
- *(release)* dispatch the Release workflow after release-plz tags
- gitignore generated docs and let xtask changes trigger Documentation

## [0.0.4](https://github.com/Finkregh/fluent-bit-logcheck/compare/v0.0.3...v0.0.4) - 2026-12-03

### Fixed

- ratatui upgrade fixes
- *(deps)* update rust crate ratatui to 0.30
- new linter
- *(deps)* update rust crate clap_mangen to 0.3.0
- *(deps)* update rust crate crossterm to 0.29

### Other

- *(release-plz)* enable git_only so releases are cut from git tags
- fix typo premissions -> permissions in security-audit job
- Merge pull request #105 from Finkregh/renovate/anyhow-1.x-lockfile
- Merge branch 'main' into renovate/regex-1.x-lockfile
- Merge branch 'main' into renovate/anyhow-1.x-lockfile
- *(deps)* update dependency dotnet-sdk to v11
- *(deps)* update docker/dockerfile docker tag to v1.29
- *(deps)* update rust crate regex to v1.13.2
- *(deps)* update rust crate anyhow to v1.0.105
- Merge pull request #89 from Finkregh/renovate/clap_complete-4.x-lockfile
- *(deps)* update rust crate clap_mangen to v0.3.4
- *(deps)* update rust crate clap_complete to v4.6.12
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.6.2
- Merge pull request #101 from Finkregh/renovate/fluent-fluent-bit-5.x
- *(deps)* update rust docker tag to v1.100.1
- *(deps)* update fluent/fluent-bit docker tag to v5.2.1
- *(deps)* update rust crate clap to v4.6.10
- Merge pull request #94 from Finkregh/renovate/fluent-fluent-bit-5.x
- Merge pull request #95 from Finkregh/renovate/thiserror-2.x-lockfile
- Merge pull request #97 from Finkregh/renovate/actions-rust-lang-setup-rust-toolchain-2.x
- *(deps)* update fluent/fluent-bit docker tag to v5.1.5
- *(deps)* update rust docker tag to v1.99.1
- *(deps)* update rust crate serde_json to v1.0.154
- *(deps)* update rust crate thiserror to v2.0.21
- *(deps)* update actions-rust-lang/setup-rust-toolchain action to v2
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.5.11
- *(deps)* update rust docker tag to v1.98.1
- Merge pull request #82 from Finkregh/renovate/regex-1.x-lockfile
- *(deps)* update rust docker tag to v1.97.1
- *(deps)* update rust crate clap to v4.6.4
- Merge pull request #76 from Finkregh/renovate/anyhow-1.x-lockfile
- Merge pull request #81 from Finkregh/renovate/clap-4.x-lockfile
- Merge pull request #85 from Finkregh/renovate/serde-monorepo
- *(deps)* update rust crate thiserror to v2.0.19
- *(deps)* update rust crate serde to v1.0.229
- *(deps)* update rust crate clap to v4.6.3
- *(deps)* update rust crate anyhow to v1.0.104
- *(deps)* update actions/setup-dotnet action to v6
- *(deps)* update rust crate regex to v1.13.1
- Merge pull request #77 from Finkregh/renovate/clap_complete-4.x-lockfile
- Merge pull request #79 from Finkregh/renovate/fluent-fluent-bit-5.x
- *(deps)* update rust docker tag to v1.97.0
- *(deps)* update rust crate regex to v1.13.0
- *(deps)* update fluent/fluent-bit docker tag to v5.0.9
- *(deps)* update rust crate clap_complete to v4.6.7
- *(deps)* update fluent/fluent-bit docker tag to v5.0.8
- *(deps)* update actions/cache action to v6
- *(deps)* update rust crate ratatui to v0.30.2
- *(deps)* update actions/checkout action to v7
- *(deps)* update docker/dockerfile docker tag to v1.25
- *(deps)* update rust crate regex to v1.12.4
- *(deps)* update fluent/fluent-bit docker tag to v5.0.7
- *(deps)* update rust crate ratatui to v0.30.1
- *(deps)* update rust crate chrono to v0.4.45
- *(deps)* update rust docker tag to v1.96.0
- *(deps)* update fluent/fluent-bit docker tag to v5.0.6
- *(deps)* update rust crate serde_json to v1.0.150
- Merge pull request #16 from Finkregh/renovate/ratatui-0.x
- *(deps)* bump rand in the cargo group across 1 directory
- move PR pars into one workflow for caching etc.
- *(deps)* update rust crate clap_complete to v4.6.5
- *(deps)* update fluent/fluent-bit docker tag to v5.0.5
- Merge pull request #37 from Finkregh/renovate/once_cell-1.x-lockfile
- Merge pull request #55 from Finkregh/renovate/rust-1.x
- *(deps)* update docker/dockerfile docker tag to v1.24
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.5.10
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.5.9
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.5.6
- *(deps)* update rust docker tag to v1.95.0
- *(deps)* update rust crate clap to v4.6.1
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.5.5
- *(deps)* update fluent/fluent-bit docker tag to v5.0.3
- *(deps)* update rust crate clap_complete to v4.6.2
- *(deps)* update softprops/action-gh-release action to v3
- *(deps)* update rust crate clap_complete to v4.6.1
- *(deps)* update actions/github-script action to v9
- *(deps)* update fluent/fluent-bit docker tag to v5.0.2
- *(deps)* update docker/dockerfile docker tag to v1.23
- *(deps)* update fluent/fluent-bit docker tag to v5.0.1
- *(deps)* update rust docker tag to v1.94.1
- *(deps)* update fluent/fluent-bit docker tag to v5
- Merge pull request #40 from Finkregh/renovate/clap_mangen-0.x-lockfile
- Merge pull request #38 from Finkregh/renovate/clap-4.x-lockfile
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.5.4
- *(deps)* update rust crate clap to v4.6.0
- *(deps)* update rust crate once_cell to v1.21.4
- *(deps)* update rust crate clap_mangen to v0.2.33
- *(deps)* update rust crate clap_complete to v4.6.0
- *(deps)* update rust crate tempfile to v3.27.0
- Merge pull request #33 from Finkregh/renovate/docker-metadata-action-6.x
- *(deps)* update rust docker tag to v1.94.0
- *(deps)* update docker/build-push-action action to v7
- *(deps)* update docker/metadata-action action to v6
- *(deps)* update docker/setup-buildx-action action to v4
- *(deps)* update docker/login-action action to v4
- *(deps)* update docker/dockerfile docker tag to v1.22
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.5.3
- *(deps)* update danielpalme/reportgenerator-github-action action to v5.5.2
- *(deps)* update actions/upload-artifact action to v7
- *(deps)* update rust crate tempfile to v3.26.0
- *(deps)* update rust crate chrono to v0.4.44
- dont update deps
- update PKGBUILD versions
- *(logcheck-fluent-bit-filter)* release v0.1.0

## [0.0.3](https://github.com/Finkregh/fluent-bit-logcheck/releases/tag/v0.0.3) - 2026-02-20

### Fixed

- disable TUI for wasm cook
- disable TUI in wasm builds
- fix-runner

### Other

- set version
- *(deps)* update rust crate clap to v4.5.60
- changelog
- wip
- use same action
- allow setting version
- fix bump arch pkg
- fix release-plz
- Merge pull request #18 from Finkregh/renovate/actions-cache-5.x
- *(deps)* update actions/upload-artifact action to v6
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- PKGBUILD aktualisieren
- Merge branch 'main' into arch-logcheck-rules
- Merge pull request #14 from Finkregh/renovate/fluent-fluent-bit-4.x
- bump rust version
- Update Rust crate clap to v4.5.59
- Update actions/github-script action to v8
- wip
- wip
