# Hi, I'm Rahul 👋

I'm a Java backend developer who likes building useful systems and understanding what happens behind the API: data flow, security, concurrency, failure handling, and the trade-offs that come with each design.

## Selected projects

### [RepoScope](https://github.com/rahulwaskale99/reposcope)

**[Open the live demo](https://rahulwaskale99.github.io/reposcope/)** · [Explore an Express pull request](https://rahulwaskale99.github.io/reposcope/?demo=pr) · [Watch the 10-second animation](https://rahulwaskale99.github.io/reposcope/images/demo.gif)

I built RepoScope to answer a question I often have during code review. If I change this file, which tests should I check first? Each building in the 3D map represents a source file. Select a test to see the chain of imports that connects it to the change.

[![RepoScope rotates the Axios code map, highlights files that depend on utils.js, and traces a test back to the changed file.](https://rahulwaskale99.github.io/reposcope/images/demo.gif)](https://rahulwaskale99.github.io/reposcope/)

### [DevMind AI](https://github.com/rahulwaskale99/devmind-ai)
I built DevMind AI for developers who need to query their own engineering documents and verify answers against source citations. I use it to find details in technical docs and revisit implementation decisions. WASKEL also analyzes uploaded Java/Spring repository ZIPs into source-linked architecture graphs, so I can inspect dependencies, trace request flows and compare captured behaviour across baseline and candidate versions.

- Java 21, Spring Boot 3.4, Spring AI core interfaces, PostgreSQL and pgvector
- Uploads text, source/configuration files, Markdown and text-based PDFs; parses and chunks documents for background embedding
- Retrieves user-scoped document chunks and returns answers with citations
- JWT authentication, saved conversations, rolling per-user request quota, and ingestion retry/recovery
- Local deterministic providers work without an external API key; optional OpenAI-compatible providers are supported
- Docker Compose, Flyway migrations, Maven wrapper, Swagger UI, Actuator and GitHub Actions CI
- WASKEL views: Architecture, Service Map, Call Graph, Impact and Request Flow, with optional Docker-isolated builds, selected tests, HTTP scenario replay and Change Replay Certificates
- Current boundaries: no Redis/Kafka, AWS deployment, multi-replica ingestion, OCR, response streaming, automatic Git crawling or production hardening

### [rate-limiter](https://github.com/rahulwaskale99/rate-limiter)
Zero-runtime-dependency Java 21 library with token bucket, leaky-bucket-style admission, sliding window log, and fixed window algorithms.
- Token bucket, leaky-bucket admission, and fixed window use CAS-based state updates; sliding window uses a short synchronized section
- The leaky-bucket implementation makes an allow/reject decision; it does not queue or pace downstream work
- Tests cover fake-clock behavior and a 1,000-virtual-thread contention check for admission limits
- Not in this version: composite limiters, keyed registry, and Redis-backed distributed limits

### [log-analyzer](https://github.com/rahulwaskale99/log-analyzer)
Zero-dependency CLI that turns log files into insight.
- Streaming parser that folds multi-line stack traces into entries
- Message normalization (ids → `*`) that groups "the same error" across thousands of lines
- Burst detection with a resetting sliding window; text & JSON reports

### [expense-tracker-api](https://github.com/rahulwaskale99/expense-tracker-api)
Spring Boot 3 REST API for personal expenses, with a PostgreSQL profile.
- CRUD with bean validation and consistent error shaping via `@RestControllerAdvice`
- Monthly summaries aggregated in SQL through interface projections
- Tests: Mockito service tests + MockMvc web-layer tests

## What I care about in code

- Small, honest abstractions — trade-offs documented where the decision was made
- Tests that pin down real behavior, including concurrency and failure paths
- Using the simplest design that solves the actual problem

## Reach me

Open an issue on any of the repositories above — that's the easiest way to start a technical conversation.
