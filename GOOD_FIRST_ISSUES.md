# Good First Issues — Open Job Spec

Welcome to the Open Job Spec (OJS) project! 👋

We are thrilled you are interested in contributing. OJS is a universal, language-agnostic standard for background job processing, and there are many ways to get involved — no matter your experience level. This guide will help you find a great first contribution and feel confident making it.

## Before You Start

1. **Read the [Contributing Guide](CONTRIBUTING.md)** for the development workflow, commit conventions, and pull request process.
2. **Browse the [Architecture Guide](https://github.com/openjobspec/openjobspec/blob/main/ARCHITECTURE.md)** to understand how the codebase is organized.
3. **Set up your local environment** by cloning the repo and running tests in the sub-project you are interested in (see commands in the root [README](../README.md)).
4. **Check the [Code of Conduct](CODE_OF_CONDUCT.md)** — we are committed to a welcoming, inclusive community.

## Finding an Issue

Look for issues labeled **`good first issue`** in the [issue tracker](https://github.com/openjobspec/.github/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22). These are curated by maintainers to be approachable for newcomers.

You can further filter by category and skill level using the labels described in the [Label Taxonomy](#label-taxonomy) section below.

---

## Good First Issues by Category

### 📝 Documentation

Improve guides, fix typos, add examples, and make the project easier to understand.

#### Beginner

| Example Issue | Sub-project | Description |
|---|---|---|
| Fix typos and broken links in spec docs | `spec/` | Proofread specification documents and correct formatting issues |
| Add inline code examples to SDK READMEs | `ojs-*-sdk/` | Add copy-pasteable usage snippets to any SDK README |
| Document environment variables | All backends | Ensure every backend README lists all supported env vars with defaults |
| Improve error message descriptions | `ojs-go-sdk/` | Expand godoc comments on exported error types |

#### Intermediate

| Example Issue | Sub-project | Description |
|---|---|---|
| Write a "Getting Started" tutorial for a specific SDK | `ojs-python-sdk/`, `ojs-rust-sdk/` | End-to-end guide: install, enqueue a job, process it |
| Add architecture diagrams | `docs/` | Create Mermaid diagrams showing the job lifecycle and backend internals |
| Document the conformance test levels | `ojs-conformance/` | Explain what each conformance level (0–4) covers and how to run them |

---

### 🧪 Testing

Expand test coverage, add edge-case tests, and improve test infrastructure.

#### Beginner

| Example Issue | Sub-project | Description |
|---|---|---|
| Add unit tests for job validation helpers | `ojs-js-sdk/` | Test input validation for `enqueue()` with missing or invalid fields |
| Add test for empty batch enqueue | `ojs-python-sdk/` | Ensure `enqueueBatch([])` returns a clear error or empty result |
| Test error responses for invalid job IDs | `ojs-go-sdk/` | Verify the client returns a meaningful error for malformed UUIDs |

#### Intermediate

| Example Issue | Sub-project | Description |
|---|---|---|
| Add retry-related conformance test cases | `ojs-conformance/` | Write JSON test definitions for retry backoff edge cases |
| Increase test coverage for workflow primitives | `ojs-js-sdk/` | Add tests for `chain`, `group`, and `batch` with error scenarios |
| Add integration tests for cron scheduling | `ojs-backend-redis/` | Test that cron-scheduled jobs are created at the correct times |

---

### 🔧 SDK Improvements

Enhance the client and worker SDKs across all supported languages.

#### Beginner

| Example Issue | Sub-project | Description |
|---|---|---|
| Improve error messages with actionable context | Any SDK | Wrap HTTP errors to include the request URL and status code |
| Add `String()` / `toString()` methods to job types | `ojs-go-sdk/`, `ojs-java-sdk/` | Implement human-readable string representations for debugging |
| Add input validation to `enqueue()` | `ojs-ruby-sdk/` | Validate that required fields (`type`, `args`) are present before sending |

#### Intermediate

| Example Issue | Sub-project | Description |
|---|---|---|
| Implement configurable HTTP timeout | `ojs-python-sdk/` | Allow users to set a custom timeout on the HTTP client |
| Add middleware example to SDK docs | `ojs-js-sdk/` | Create a logging middleware example using the `next()` pattern |
| Add batch cancel support | `ojs-rust-sdk/` | Implement `cancelBatch()` following the HTTP binding spec |

---

### 🗄️ Backend Fixes

Work on the server implementations that power job processing.

#### Beginner

| Example Issue | Sub-project | Description |
|---|---|---|
| Add missing HTTP response headers | `ojs-backend-redis/` | Ensure `Content-Type: application/json` is set on all JSON responses |
| Improve startup log messages | Any backend | Log the server version, listen address, and backend type on startup |
| Add health check endpoint logging | `ojs-backend-postgres/` | Log when the health check detects a database connection issue |

#### Intermediate

| Example Issue | Sub-project | Description |
|---|---|---|
| Add request ID middleware | `ojs-backend-redis/` | Generate and propagate a unique request ID via `X-Request-ID` header |
| Improve graceful shutdown logging | `ojs-backend-postgres/` | Log in-flight job counts during the shutdown drain period |
| Add metrics for job state transitions | Any backend | Emit counters when jobs transition between lifecycle states |

---

### 🌐 Website & Tooling

Improve the project website, playground, CLI, and developer tools.

#### Beginner

| Example Issue | Sub-project | Description |
|---|---|---|
| Fix responsive layout issues | `website/` | Test and fix mobile rendering of the documentation pages |
| Add syntax highlighting to code samples | `website/` | Ensure all code blocks specify the correct language for highlighting |
| Improve CLI help text | `ojs-cli/` | Make `--help` output clearer with examples for common commands |

#### Intermediate

| Example Issue | Sub-project | Description |
|---|---|---|
| Add a "copy to clipboard" button for code samples | `website/` | Enhance code block UX on the documentation site |
| Add JSON Schema validation to the playground | `ojs-playground/` | Validate user input against the OJS JSON Schema in real time |
| Add shell completions for the CLI | `ojs-cli/` | Generate bash/zsh/fish completions for all CLI commands |

---

## Label Taxonomy

We use a structured label system to make it easy to find issues that match your skills:

### Skill Level

| Label | Meaning |
|---|---|
| `good first issue` | Suitable for first-time contributors |
| `beginner` | No prior OJS knowledge required; isolated change |
| `intermediate` | Some familiarity with the sub-project or OJS concepts needed |

### Category

| Label | Area |
|---|---|
| `area:docs` | Documentation, guides, READMEs |
| `area:testing` | Test coverage, conformance tests, CI |
| `area:sdk` | Client/worker SDKs (any language) |
| `area:backend` | Server implementations (Redis, Postgres, NATS, Kafka, SQS, Lite, AMQP) |
| `area:website` | Project website and playground |
| `area:tooling` | CLI, VS Code extension, developer tools |

### Language

| Label | Language |
|---|---|
| `lang:go` | Go |
| `lang:typescript` | TypeScript / JavaScript |
| `lang:python` | Python |
| `lang:java` | Java |
| `lang:rust` | Rust |
| `lang:ruby` | Ruby |
| `lang:dotnet` | .NET / C# |
| `lang:php` | PHP |

### Metadata

| Label | Meaning |
|---|---|
| `mentor available` | A maintainer has volunteered to guide you |
| `time:small` | Estimated < 2 hours |
| `time:medium` | Estimated 2–8 hours |
| `time:large` | Estimated 1–3 days |

---

## Mentorship Process

We want every new contributor to succeed. Here is how to get help:

1. **Comment on the issue.** Write a short message like _"I'd like to work on this!"_ and a maintainer will assign it to you. If the issue has the `mentor available` label, the mentor listed will be your primary point of contact.

2. **Ask questions early.** If anything is unclear — the requirements, the codebase, or the tooling — ask in the issue thread or in [GitHub Discussions](https://github.com/openjobspec/spec/discussions). There are no silly questions.

3. **Open a draft PR.** Once you start working, open a **draft pull request** as soon as you have initial code. This lets maintainers give early feedback before you invest too much time.

4. **Expect a review within a few business days.** Maintainers aim to provide constructive, detailed reviews. If you have not heard back in a week, feel free to ping the thread.

5. **Celebrate your contribution!** After your PR is merged, you will be recognized in the project's changelog and contributor list. 🎉

---

## Tips for a Great First Contribution

- **Start small.** A well-crafted one-line fix is more valuable than a sprawling, unfocused change.
- **Read the existing code.** Spend 15–20 minutes reading the sub-project before writing code. Follow the established patterns.
- **Run the tests locally.** Every sub-project has test commands listed in its README or Makefile. Make sure tests pass before and after your change.
- **Write clear commit messages.** We follow [Conventional Commits](https://www.conventionalcommits.org/) — see the [Contributing Guide](CONTRIBUTING.md#commit-messages) for examples.
- **One PR per issue.** Keep pull requests focused on a single change.

---

## Still Not Sure Where to Start?

Open a thread in [GitHub Discussions](https://github.com/openjobspec/spec/discussions) with the title _"Looking for my first contribution"_ and tell us:

- What languages you are comfortable with
- What areas interest you (SDKs, backends, docs, testing, etc.)
- How much time you can invest

A maintainer will help match you with a perfect first issue.

---

Thank you for making background job processing better for everyone! 🚀
