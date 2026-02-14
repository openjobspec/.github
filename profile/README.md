<p align="center">
  <a href="https://openjobspec.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://openjobspec.org/img/logo-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://openjobspec.org/img/logo-light.svg">
      <img alt="Open Job Spec" src="https://openjobspec.org/img/logo-light.svg" width="360">
    </picture>
  </a>
</p>

<p align="center">
  <strong>The open, language-agnostic standard for background job processing.</strong>
</p>

<p align="center">
  <a href="https://openjobspec.org/spec/v1/ojs-core">Specification</a> ·
  <a href="https://openjobspec.org">Website</a> ·
  <a href="https://playground.openjobspec.org">Playground</a> ·
  <a href="https://github.com/openjobspec/spec/discussions">Discussions</a>
</p>

---

## What is Open Job Spec?

**Open Job Spec (OJS)** is a vendor-neutral envelope format and protocol for background job processing. It defines a universal standard so that producers, consumers, and backends can interoperate regardless of language, framework, or infrastructure.

OJS provides:

- 🎯 **Universal job envelope** — A single schema for job metadata, args, and lifecycle state
- 🔄 **8-state lifecycle** — `scheduled → available → pending → active → completed/retryable/cancelled/discarded`
- 🌐 **Protocol bindings** — HTTP and gRPC, with extensible transport support
- 📦 **Wire formats** — JSON and Protobuf serialization
- 🔌 **Extensions** — Retries, cron scheduling, workflows, unique jobs, middleware, and events

Think of it as [CloudEvents](https://cloudevents.io), but for background jobs.

## Ecosystem

### 📋 Specification & Schema

| Repository | Description |
|:-----------|:------------|
| [**spec**](https://github.com/openjobspec/spec) | Core specification, extensions, and RFC process |
| [**ojs-json-schema**](https://github.com/openjobspec/ojs-json-schema) | JSON Schema (draft 2020-12) validation definitions |
| [**ojs-proto**](https://github.com/openjobspec/ojs-proto) | Protocol Buffer / gRPC service definitions |
| [**ojs-conformance**](https://github.com/openjobspec/ojs-conformance) | Language-agnostic conformance test suite (5 levels) |

### 🖥️ Reference Backends

| Repository | Stack | Status |
|:-----------|:------|:-------|
| [**ojs-backend-redis**](https://github.com/openjobspec/ojs-backend-redis) | Go + Redis 7 + Lua scripts | [![CI](https://github.com/openjobspec/ojs-backend-redis/actions/workflows/ci.yml/badge.svg)](https://github.com/openjobspec/ojs-backend-redis/actions) |
| [**ojs-backend-postgres**](https://github.com/openjobspec/ojs-backend-postgres) | Go + PostgreSQL 15 + SKIP LOCKED | [![CI](https://github.com/openjobspec/ojs-backend-postgres/actions/workflows/ci.yml/badge.svg)](https://github.com/openjobspec/ojs-backend-postgres/actions) |

### 📚 Official SDKs

| Repository | Language | Package |
|:-----------|:---------|:--------|
| [**ojs-go-sdk**](https://github.com/openjobspec/ojs-go-sdk) | Go | `go get github.com/openjobspec/ojs-go-sdk` |
| [**ojs-js-sdk**](https://github.com/openjobspec/ojs-js-sdk) | TypeScript / JavaScript | `npm install @openjobspec/sdk` |
| [**ojs-python-sdk**](https://github.com/openjobspec/ojs-python-sdk) | Python | `pip install openjobspec` |
| [**ojs-java-sdk**](https://github.com/openjobspec/ojs-java-sdk) | Java 21+ | Maven Central |
| [**ojs-rust-sdk**](https://github.com/openjobspec/ojs-rust-sdk) | Rust | `cargo add openjobspec` |
| [**ojs-ruby-sdk**](https://github.com/openjobspec/ojs-ruby-sdk) | Ruby | `gem install openjobspec` |

### 🛠️ Tools

| Repository | Description |
|:-----------|:------------|
| [**ojs-playground**](https://github.com/openjobspec/ojs-playground) | Interactive browser-based IDE — define jobs, visualize lifecycles, simulate retries |
| [**website**](https://github.com/openjobspec/website) | Source for [openjobspec.org](https://openjobspec.org) |

## Quick Start

```bash
# Enqueue a job via HTTP
curl -X POST http://localhost:8080/api/v1/jobs \
  -H "Content-Type: application/json" \
  -d '{
    "type": "email.send",
    "args": ["user@example.com", "Welcome!", "Thanks for signing up."],
    "queue": "default"
  }'
```

Every SDK follows the same pattern — **Client** (producer) and **Worker** (consumer):

```typescript
// TypeScript — Enqueue
const client = new OJSClient({ baseUrl: "http://localhost:8080" });
await client.enqueue({ type: "email.send", args: ["user@example.com"] });

// TypeScript — Process
const worker = new OJSWorker({ baseUrl: "http://localhost:8080" });
worker.register("email.send", async (job) => {
  await sendEmail(...job.args);
});
await worker.start();
```

## Architecture

OJS follows a three-layer model inspired by [CloudEvents](https://cloudevents.io):

```
┌─────────────────────────────────────────────┐
│  Layer 3: Protocol Bindings                 │
│  HTTP · gRPC                                │
├─────────────────────────────────────────────┤
│  Layer 2: Wire Formats                      │
│  JSON · Protobuf                            │
├─────────────────────────────────────────────┤
│  Layer 1: Core Specification                │
│  Job Envelope · Lifecycle · Operations      │
└─────────────────────────────────────────────┘
```

## Get Involved

We welcome contributions of all kinds. Here's how you can help:

- 🐛 **Report bugs** — Found an issue? [Open a bug report](https://github.com/openjobspec/.github/issues/new?template=bug_report.yml)
- 💡 **Request features** — Have an idea? [Submit a feature request](https://github.com/openjobspec/.github/issues/new?template=feature_request.yml)
- 📝 **Propose spec changes** — All changes go through our [RFC process](https://github.com/openjobspec/spec/blob/main/CONTRIBUTING.md#rfc-process)
- 🔧 **Build an implementation** — Write an OJS backend or SDK in a new language
- ✅ **Run conformance tests** — Validate implementations with our [test suite](https://github.com/openjobspec/ojs-conformance)
- 💬 **Join the discussion** — [GitHub Discussions](https://github.com/openjobspec/spec/discussions)

Please read our [Contributing Guide](https://github.com/openjobspec/.github/blob/main/CONTRIBUTING.md) and [Code of Conduct](https://github.com/openjobspec/.github/blob/main/CODE_OF_CONDUCT.md) before participating.

## License

All Open Job Spec projects are licensed under the [Apache License 2.0](https://github.com/openjobspec/.github/blob/main/LICENSE).
