# Open Job Spec — Project Governance

This document describes the governance model for the Open Job Spec (OJS) project,
modeled after CNCF projects such as CloudEvents and OpenTelemetry.

## Mission

Open Job Spec exists to provide an **open, vendor-neutral standard for background job
processing**. Our goal is to eliminate proprietary lock-in, enable cross-language
interoperability, and give every developer and organization a universal foundation for
building reliable asynchronous workloads.

## Principles

- **Openness** — All decisions are made in public. Discussions, proposals, and votes
  happen on GitHub.
- **Transparency** — Meeting notes, decision rationale, and project roadmaps are
  publicly accessible.
- **Merit-based** — Influence is earned through sustained, quality contributions.
- **Consensus-driven** — We seek rough consensus before making decisions. Voting is a
  last resort.
- **Vendor neutrality** — No single company or individual may exert undue influence over
  the specification or its implementations.

## Roles

### Contributors

Anyone who contributes to the project in any form: opening issues, submitting pull
requests, participating in discussions, writing documentation, or building
implementations.

**Rights:**
- Submit pull requests to any repository
- Participate in GitHub Discussions and SIG meetings
- Vote in community polls

### Reviewers

Contributors who have demonstrated expertise in a specific area and are trusted to
provide high-quality code review.

**Rights (in addition to Contributor rights):**
- Listed in `CODEOWNERS` for specific paths
- Review and approve pull requests in their area of expertise
- Triage issues in their area

**How to become a Reviewer:**
- Nominated by a Maintainer or SIG lead
- Demonstrated sustained review activity (minimum 10 substantive reviews)
- Approved by the relevant SIG lead or Maintainer

### Committers

Experienced contributors with write access to specific repositories.

**Rights (in addition to Reviewer rights):**
- Merge pull requests in their assigned repositories
- Manage releases for their repositories
- Triage and label issues

**How to become a Committer:**
- Nominated by a Maintainer, citing specific contributions
- At least 3 months of sustained contribution to the repository
- Approved by a majority of the repository's Maintainers

### Maintainers

Senior contributors with full write access and authority to approve specification
changes.

**Rights (in addition to Committer rights):**
- Write access to all repositories in the `openjobspec` organization
- Approve and merge specification changes (RFCs)
- Vote on governance and cross-cutting decisions
- Nominate new Committers and Reviewers
- Represent the project externally

**Responsibilities:**
- Review and merge pull requests
- Triage issues and ensure code quality
- Mentor new contributors
- Participate in monthly community calls
- Act in the best interest of the project and its community

**How to become a Maintainer:**
1. An existing Maintainer nominates a candidate, citing their contributions
2. The nomination is discussed among existing Maintainers (minimum 2-week discussion)
3. Approval requires supermajority (2/3) of existing Maintainers
4. The new Maintainer is granted organization-wide repository access

**Current Maintainer Teams** (via [CODEOWNERS](./CODEOWNERS)):
- `@openjobspec/maintainers` — Default reviewers for all changes
- `@openjobspec/spec-editors` — Specification, schema, proto, conformance
- `@openjobspec/backend-maintainers` — All reference backends
- `@openjobspec/sdk-maintainers` — All official SDKs

### Removing Maintainers

- **Voluntary:** A Maintainer may step down at any time
- **Inactivity:** After 12 months of inactivity, Maintainer status may be revoked
  (with prior notice and opportunity to respond)
- **Code of Conduct violation:** Serious or repeated violations may result in removal
  after investigation

## Special Interest Groups (SIGs)

SIGs are standing groups of contributors focused on a specific area of the project. Each
SIG has one or more leads who coordinate the group's work.

### SIG-Spec

**Scope:** Specification evolution, RFC process, JSON Schema, Protobuf definitions,
conformance test suite.

**Responsibilities:**
- Shepherd RFCs through the staged process (Stage 0–3)
- Maintain specification consistency and adherence to the
  [style guide](./spec/CONTRIBUTING.md#style-guide-for-spec-text)
- Ensure all MUST requirements include rationale
- Manage RFC numbering and tracking
- Maintain the conformance test suite

**Repositories:** `spec/`, `ojs-json-schema/`, `ojs-proto/`, `ojs-conformance/`

### SIG-SDK

**Scope:** SDK development across all official languages.

**Responsibilities:**
- Maintain feature parity across all 8 official SDKs
  (Go, TypeScript, Python, Java, Rust, Ruby, .NET, PHP)
- Review and merge SDK pull requests
- Coordinate new SDK onboarding
- Maintain SDK parity tracking ([SDK_PARITY.md](./SDK_PARITY.md))

**Repositories:** `ojs-go-sdk/`, `ojs-js-sdk/`, `ojs-python-sdk/`, `ojs-java-sdk/`,
`ojs-rust-sdk/`, `ojs-ruby-sdk/`, `ojs-dotnet-sdk/`, `ojs-php-sdk/`, `ojs-wasm-sdk/`

### SIG-Backend

**Scope:** Backend implementations and conformance certification.

**Responsibilities:**
- Maintain all 7 reference backends
  (Redis, PostgreSQL, NATS, Kafka, SQS, Lite, AMQP)
- Ensure all backends pass conformance tests at the appropriate level
- Review backend-related pull requests
- Maintain backend parity tracking ([BACKEND_PARITY.md](./BACKEND_PARITY.md))
- Publish performance benchmarks

**Repositories:** `ojs-backend-redis/`, `ojs-backend-postgres/`, `ojs-backend-nats/`,
`ojs-backend-kafka/`, `ojs-backend-sqs/`, `ojs-backend-lite/`,
`ojs-go-backend-common/`

### SIG-Tooling

**Scope:** CLI, Admin UI, Playground, IDE extensions, and developer experience tooling.

**Responsibilities:**
- Maintain the OJS CLI, Admin UI, and Playground
- Develop and maintain IDE extensions (VS Code, etc.)
- Maintain the CloudEvents bridge and event integrations
- Improve developer experience across the ecosystem

**Repositories:** `ojs-cli/`, `ojs-admin-ui/`, `ojs-playground/`, `ojs-vscode/`,
`ojs-cloudevents-bridge/`, `ojs-event-bridge/`

### SIG Governance

Each SIG operates with the following structure:

- **SIG Lead(s):** 1–2 leads per SIG, appointed by Maintainers
- **Meetings:** Scheduled as needed (minimum monthly for active SIGs)
- **Communication:** Dedicated GitHub Discussion category per SIG
- **Decision making:** Lazy consensus within the SIG's scope; escalate to Maintainers
  for cross-cutting concerns

## Decision Making

### Lazy Consensus (Minor Changes)

Day-to-day decisions — merging routine PRs, triaging issues, managing releases — are
made by Maintainers or Committers within their repositories. No formal vote is needed.

A PR may be merged after receiving at least one approving review from a Maintainer or
relevant Committer, provided no sustained objections exist after a reasonable review
period (typically 48 hours for routine changes).

### Supermajority Vote (Specification Changes)

Changes to the specification require a **supermajority (2/3) vote** of Maintainers.
This applies to:

- Advancing an RFC from Stage 2 (Draft) to Stage 3 (Accepted)
- Any change to the core specification documents
- Adding or removing protocol bindings or wire formats
- Changes to conformance levels or test requirements

### RFC Process (Breaking Changes)

All non-trivial changes to the specification follow the **RFC process** defined in
[spec/CONTRIBUTING.md](./spec/CONTRIBUTING.md#rfc-process):

| Stage | Name | Minimum Duration | Requirements |
|-------|------|-----------------|--------------|
| 0 | Strawman | 2 weeks | Problem statement and rough direction |
| 1 | Proposal | 4 weeks | Detailed design, draft spec text, alternatives |
| 2 | Draft | 8 weeks | Reference implementation, conformance tests, prototypes in ≥2 languages |
| 3 | Accepted | — | Editorial review complete, supermajority Maintainer approval |

### Cross-Cutting Decisions

Decisions that affect multiple repositories or the project as a whole require rough
consensus among Maintainers. Examples:

- Adding a new official SDK language
- Changing the project's license
- Modifying this governance document
- Adopting new tooling or infrastructure
- Accepting a new reference backend

Discussion happens in [GitHub Discussions](https://github.com/openjobspec/spec/discussions)
or in a dedicated issue with a minimum 2-week comment period.

## Meetings

### Monthly Community Call

- **Frequency:** First Tuesday of every month
- **Duration:** 60 minutes
- **Agenda:** Published 1 week in advance via GitHub Discussions
- **Notes:** Published within 48 hours of each call
- **Topics:** Project updates, RFC status, release planning, community Q&A
- **Open to all:** Anyone may attend and participate

### SIG Meetings

- Scheduled by SIG leads as needed (minimum monthly for active SIGs)
- Agenda and notes published in the relevant GitHub Discussion category
- Open to all contributors

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](./spec/CODE_OF_CONDUCT.md).
By participating, you agree to uphold its standards.

Report unacceptable behavior to [conduct@openjobspec.org](mailto:conduct@openjobspec.org).

Enforcement follows the graduated response defined in the Code of Conduct:
Correction → Warning → Temporary Ban → Permanent Ban.

## Release Process

### Specification Releases

1. **Semantic Versioning:** The specification follows [SemVer](https://semver.org/).
   Breaking changes require a major version bump.
2. **Release Candidates:** Major and minor releases go through at least one RC period
   (minimum 4 weeks) before final release.
3. **Release approval:** Requires supermajority (2/3) of Maintainers.
4. **Changelog:** Every release includes a detailed changelog documenting all changes.

### SDK and Backend Releases

- SDKs and backends version independently but track spec compatibility.
- Each release MUST declare which specification version it targets.
- Releases follow the standard PR review and merge process.

### Conformance Certification

- Implementations may apply for conformance certification by running the
  [ojs-conformance](./ojs-conformance/) test suite.
- Certification is granted per conformance level (0–4).
- Certified implementations are listed in
  [docs/certified-implementations.md](./docs/certified-implementations.md).
- Certification MUST be re-validated for each new specification release.

## Conflict Resolution

Conflicts are resolved through a structured escalation path:

1. **Within the PR/Issue:** Contributors attempt to resolve disagreements through
   discussion on the relevant PR or issue.
2. **SIG escalation:** If resolution is not reached, the relevant SIG lead mediates.
3. **Maintainer escalation:** If the SIG cannot resolve the conflict, it is escalated to
   the full Maintainer group for a vote (simple majority for procedural issues,
   supermajority for specification changes).
4. **Steering Committee:** For governance disputes or conflicts of interest involving
   Maintainers, a Steering Committee (composed of all Maintainers) makes the final
   determination. If OJS is accepted into the CNCF, the CNCF TOC serves as the
   ultimate escalation path.

## Amendments

This governance document may be amended through a pull request. Amendments require:

- Approval from at least 2/3 of Maintainers
- A minimum discussion period of 2 weeks
- No sustained objections from any Maintainer

---

*This governance model is designed to scale with the project. As the OJS community grows,
we will evolve it to meet the community's needs while maintaining our commitment to
openness, transparency, and vendor neutrality.*
