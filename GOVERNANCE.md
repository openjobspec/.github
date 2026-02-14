# Open Job Spec Governance

This document describes the governance model for the Open Job Spec (OJS) project.

## Principles

OJS governance is guided by these principles:

- **Openness** — All decisions are made in public. Discussions, proposals, and votes happen on GitHub.
- **Transparency** — Meeting notes, decision rationale, and project roadmaps are publicly accessible.
- **Merit-based** — Influence is earned through sustained, quality contributions.
- **Consensus-driven** — We seek rough consensus before making decisions. Voting is a last resort.

## Roles

### Contributors

Anyone who contributes to the project in any form: opening issues, submitting pull requests, participating in discussions, writing documentation, or building implementations.

Contributors are the lifeblood of OJS. Every contribution, no matter how small, is valued.

### Maintainers

Maintainers have write access to one or more repositories. They are responsible for:

- Reviewing and merging pull requests
- Triaging issues
- Ensuring code quality and test coverage
- Managing releases for their repositories
- Mentoring new contributors

Maintainers are expected to act in the best interest of the project and its community.

### Spec Editors

Spec Editors are maintainers of the [spec](https://github.com/openjobspec/spec) repository with additional responsibilities:

- Reviewing and shepherding RFCs through the staged process (Stage 0-3)
- Ensuring specification consistency, precision, and adherence to the style guide
- Performing final editorial review before spec text is merged
- Maintaining the RFC numbering and tracking system
- Ensuring all MUST requirements include rationale

### Project Lead

The Project Lead provides overall direction for the project:

- Setting project vision and roadmap priorities
- Tie-breaking when consensus cannot be reached
- Coordinating releases across repositories
- Approving new Maintainer nominations
- Representing the project externally

## Decision Making

### Day-to-Day Decisions

Maintainers make day-to-day decisions within their repositories. This includes merging PRs, triaging issues, and managing releases. No formal process is needed for routine decisions.

### Specification Changes

All non-trivial changes to the specification follow the **RFC process** defined in [spec/CONTRIBUTING.md](https://github.com/openjobspec/spec/blob/main/CONTRIBUTING.md#rfc-process):

1. **Stage 0 (Strawman)** — Problem identification, 2-week minimum discussion
2. **Stage 1 (Proposal)** — Detailed design with draft spec text, 4-week minimum review
3. **Stage 2 (Draft)** — Reference implementation + conformance tests, prototypes in 2+ languages, 8-week stabilization
4. **Stage 3 (Accepted)** — Editorial review complete, merged into spec

### Cross-Cutting Decisions

Decisions that affect multiple repositories or the project as a whole require **rough consensus** among Maintainers. Examples include:

- Adding a new official SDK language
- Changing the project's license
- Modifying this governance document
- Adopting new tooling or infrastructure

Discussion happens in [GitHub Discussions](https://github.com/openjobspec/spec/discussions) or in a dedicated issue. A decision is reached when there is broad agreement and no sustained objections.

### Tie-Breaking

If consensus cannot be reached after good-faith discussion, the Project Lead has the final say. This authority should be exercised rarely and with clear justification.

## Adding Maintainers

New Maintainers are added through the following process:

1. An existing Maintainer nominates a candidate, citing their contributions
2. The nomination is discussed among existing Maintainers
3. The Project Lead approves (or declines) the nomination
4. The new Maintainer is granted appropriate repository access

Criteria for Maintainer nomination:

- Sustained, high-quality contributions over a meaningful period
- Demonstrated understanding of the project's goals and architecture
- Constructive participation in code reviews and discussions
- Alignment with the project's Code of Conduct

## Removing Maintainers

Maintainers may be removed in the following circumstances:

- **Voluntary:** A Maintainer may step down at any time by notifying the Project Lead
- **Inactivity:** After 12 months of inactivity, the Project Lead may revoke Maintainer status (with prior notice and opportunity to respond)
- **Code of Conduct violation:** Serious or repeated violations may result in removal, as determined by the Project Lead after investigation

## Versioning

- The specification follows [Semantic Versioning](https://semver.org/)
- Breaking changes require a major version bump
- All specification changes go through the RFC process
- SDKs and backends version independently but track spec compatibility

## Amendments

This governance document may be amended through a pull request to the [.github](https://github.com/openjobspec/.github) repository. Amendments require:

- Approval from the Project Lead
- Approval from at least 2 Maintainers
- A minimum discussion period of 2 weeks

---

*This governance model is intentionally lightweight. As the project grows, we will evolve it to meet the community's needs.*
