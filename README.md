# .github

Organization-level community health files and shared configuration for the [Open Job Spec](https://github.com/openjobspec) project.

Cross-repository documentation and release orchestration live in [`openjobspec/openjobspec`](https://github.com/openjobspec/openjobspec). This repository owns only organization community defaults and reusable workflows.

## What is This Repository?

This is the special `.github` repository for the `openjobspec` GitHub organization. Files in this repository are inherited by all repositories in the organization that do not have their own versions.

## Contents

### Community Health Files

| File | Purpose |
|------|---------|
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor Covenant Code of Conduct |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute to OJS projects |
| [SECURITY.md](SECURITY.md) | Security vulnerability reporting policy |
| [SUPPORT.md](SUPPORT.md) | Where to get help |
| [GOVERNANCE.md](GOVERNANCE.md) | Project governance and decision-making |
| [LICENSE](LICENSE) | Apache License 2.0 |

### Templates

| File | Purpose |
|------|---------|
| [Bug Report](.github/ISSUE_TEMPLATE/bug_report.yml) | Issue template for bug reports |
| [Feature Request](.github/ISSUE_TEMPLATE/feature_request.yml) | Issue template for feature requests |
| [RFC Proposal](.github/ISSUE_TEMPLATE/rfc_proposal.yml) | Issue template for spec change proposals |
| [Pull Request](.github/pull_request_template.md) | Pull request template |

### Configuration

| File | Purpose |
|------|---------|
| [FUNDING.yml](FUNDING.yml) | Sponsorship / funding links |
| [CODEOWNERS](.github/CODEOWNERS) | Default code review assignment |

### Reusable Workflows

| File | Purpose |
|------|---------|
| [ci-go.yml](.github/workflows/ci-go.yml) | Reusable Go CI (vet + test) |
| [ci-node.yml](.github/workflows/ci-node.yml) | Reusable Node.js CI (lint + test) |
| [ci-python.yml](.github/workflows/ci-python.yml) | Reusable Python CI (ruff + mypy + pytest) |
| [ci-rust.yml](.github/workflows/ci-rust.yml) | Reusable Rust CI (format + clippy + test) |
| [ci-java.yml](.github/workflows/ci-java.yml) | Reusable Java CI (maven build + test) |
| [ci-ruby.yml](.github/workflows/ci-ruby.yml) | Reusable Ruby CI (rspec) |
| [ci-dotnet.yml](.github/workflows/ci-dotnet.yml) | Reusable .NET CI (restore + build + test) |
| [ci-php.yml](.github/workflows/ci-php.yml) | Reusable PHP CI (Composer validation + test) |
| [codeql.yml](.github/workflows/codeql.yml) | Reusable CodeQL analysis |
| [dependabot-automerge.yml](.github/workflows/dependabot-automerge.yml) | Reusable guarded Dependabot auto-merge |

### Organization Profile

The [profile/README.md](profile/README.md) is displayed on the [openjobspec organization page](https://github.com/openjobspec) on GitHub.

## Using Reusable Workflows

To use a shared workflow in another repository:

```yaml
jobs:
  ci:
    uses: openjobspec/.github/.github/workflows/ci-go.yml@v0.5.0
    with:
      go-version: "1.24"
```

Pin reusable workflows to a released tag or full commit SHA. Do not reference a mutable branch.

## Links

- **Organization:** [github.com/openjobspec](https://github.com/openjobspec)
- **Organization metadata and release train:** [github.com/openjobspec/openjobspec](https://github.com/openjobspec/openjobspec)
- **Website:** [openjobspec.org](https://openjobspec.org)
- **Specification:** [github.com/openjobspec/spec](https://github.com/openjobspec/spec)
- **Discussions:** [github.com/openjobspec/spec/discussions](https://github.com/openjobspec/spec/discussions)
