# Changelog

All notable changes to the Open Job Spec organization configuration are documented in this file.

## [0.5.0] - 2026-09-02

### Added

- Reusable CI workflows for Go, Node.js, Python, Java, Rust, Ruby, .NET, and PHP.
- Reusable CodeQL and guarded Dependabot auto-merge workflows.
- Semantic workflow validation and immutable action-reference enforcement.

### Changed

- Scoped this repository to organization community defaults and reusable workflows.
- Moved cross-repository release orchestration to `openjobspec/openjobspec`.
- Updated supported runtime defaults and standalone Go module validation.

### Security

- Pinned every external GitHub Action to a full commit SHA.
- Restricted repository security automation to checks that are valid for the organization configuration repository.
