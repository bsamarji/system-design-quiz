# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.1] - 2026-12-04

### Fixed

- Fixed a first-launch error on Linux and Windows when the parent directory for saved progress was missing.

## [0.1.0] - 2026-12-03

### Added

- A terminal quiz (`sdquiz`) with 43 scenario-based questions across 14 system design topics, including caching, replication, and load balancing.
- Immediate feedback with the correct answer and an explanation. You can skip questions, return to unanswered ones, and revisit your answers.
- Automatic local saves so you can quit and resume at the same question.
- A final score, percentage, letter grade, and list of topics to revisit based on the questions you missed.
- Prebuilt binaries for macOS, Linux with glibc, and Windows x64, with shell, PowerShell, Homebrew, and Windows MSI installation options.
