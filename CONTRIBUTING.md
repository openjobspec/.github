# Contributing to Open Job Spec

Welcome, and thank you for your interest in contributing to the Open Job Spec (OJS) project! Whether you are reporting a bug, proposing a feature, building an SDK, or improving the specification, your contribution matters and we are glad you are here.

## Table of Contents

- [Ways to Contribute](#ways-to-contribute)
- [Specification Changes](#specification-changes)
- [Code Contributions](#code-contributions)
- [Code Style](#code-style)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)
- [Community](#community)

## Ways to Contribute

There are many ways to contribute to OJS:

- **Report bugs** — Found an issue? Open a [bug report](https://github.com/openjobspec/.github/issues/new?template=bug_report.yml)
- **Suggest features** — Have an idea? Submit a [feature request](https://github.com/openjobspec/.github/issues/new?template=feature_request.yml)
- **Fix issues** — Browse open issues and submit a fix
- **Tackle a good first issue** — New to OJS? Check the **[Good First Issues Guide](GOOD_FIRST_ISSUES.md)** for curated, newcomer-friendly tasks with mentorship
- **Build a new SDK or backend** — Implement OJS in a new language or for a new datastore
- **Write documentation** — Improve guides, examples, or API docs
- **Improve conformance tests** — Expand test coverage in [ojs-conformance](https://github.com/openjobspec/ojs-conformance)
- **Propose spec changes** — Submit an [RFC proposal](https://github.com/openjobspec/.github/issues/new?template=rfc_proposal.yml)

## Specification Changes

All non-trivial changes to the OJS specification go through a formal **RFC process** with four stages (Stage 0 through Stage 3). This ensures thorough review and that designs are truly language-agnostic.

For full details on the RFC process, style guide for spec text, and protocol extension registration, see:

**[spec/CONTRIBUTING.md](https://github.com/openjobspec/spec/blob/main/CONTRIBUTING.md)**

## Code Contributions

For SDKs, backends, and tooling:

1. **Fork** the repository and create a branch from `main`
2. **Make your changes** following the existing patterns in the codebase
3. **Add tests** that cover your changes
4. **Run the test suite** to ensure nothing is broken
5. **Submit a pull request** using the provided template

### Repository-Specific Commands

Each repository has its own build, test, and lint commands. Check the `README.md` or `Makefile` in the specific repository for details. Common patterns:

| Language | Test | Lint |
|----------|------|------|
| Go | `go test ./... -race -cover` | `go vet ./...` |
| TypeScript | `npm test` | `npm run lint` |
| Python | `pytest` | `ruff check . && mypy src/` |
| Java | `mvn test` | — |
| Rust | `cargo test` | `cargo clippy` |
| Ruby | `bundle exec rspec` | — |
| .NET | `dotnet test` | `dotnet build --warnaserror` |
| PHP | `php vendor/bin/phpunit` | `php -l src/*.php` |

## Code Style

- Follow the existing patterns and conventions in each repository
- Keep changes focused — one logical change per pull request
- Add comments only where the logic is non-obvious
- Ensure your code passes all existing linters and checks

## Commit Messages

We use [Conventional Commits](https://www.conventionalcommits.org/) for clear, structured history:

```
feat: add batch enqueue support to Python SDK
fix: correct retry delay calculation for exponential backoff
docs: update HTTP binding examples
test: add conformance tests for workflow cancellation
chore: update CI to Go 1.22
```

## Pull Request Process

1. Fill out the pull request template completely
2. Ensure all CI checks pass
3. Link to any related issues
4. Wait for a maintainer review — we aim to review PRs within a few business days
5. Address any requested changes
6. Once approved, a maintainer will merge your PR

## Community

- **Discussions:** [github.com/openjobspec/spec/discussions](https://github.com/openjobspec/spec/discussions)
- **Website:** [openjobspec.org](https://openjobspec.org)
- **Code of Conduct:** [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- **Security Issues:** [SECURITY.md](SECURITY.md)

## License

By submitting a contribution to this project, you agree that your contribution is licensed under the [Apache License, Version 2.0](LICENSE). You represent that you have the right to license your contribution under this license.

---

Thank you for helping make background job processing better for everyone!
