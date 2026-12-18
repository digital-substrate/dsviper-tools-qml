# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This application has its own version line, independent from the `dsviper`
runtime version (declared as a dependency in `requirements.txt`).

## [Unreleased]

### Changed

- **Requires `dsviper >= 1.2.34`**, which loads a commit faster. The commit-program views already
  needed 1.2.31, the first binding to name the Commit opcodes and programs `CommitOpcode*` and
  `CommitProgram`; earlier wheels call them `ValueOpcode*` and `ValueProgram`.

### Fixed

- **`cdbe` opens a commit of millions of documents in half the time** (dsviper-components-qml). The
  commit-program model formatted every opcode at open and at each state change: with a commit
  writing 4.1 million documents, the database took 22 s to open, and the model's refresh at each
  state change 6.7 s. A row is now formatted the first time the view shows it: the open takes 10 s,
  the time of the commit state.

## [1.2.0] - 2026-06-17

First standalone release of the Database / CommitDatabase tooling (QML port).

### Added
- QML GUI tools (`cdbe`, `dbe`) around a Database / CommitDatabase.
- Runs on Python 3.10–3.14; requires dsviper >= 1.2.16.
- Independent version line (`_version.py`), reported via the application
  version and the About panel, decoupled from the `dsviper` runtime.
