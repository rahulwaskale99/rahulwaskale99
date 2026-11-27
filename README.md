# Hi, I'm Rahul 👋

I'm a Java backend developer who likes building useful systems and understanding what happens behind the API: data flow, security, concurrency, failure handling, and the trade-offs that come with each design.

## Selected projects

### [DevMind AI](https://github.com/rahulwaskale99/devmind-ai)
I built DevMind AI for developers who want to ask questions about their own engineering documents and still see where an answer came from. I use it as a way to explore a codebase, find details in technical docs, and revisit implementation decisions without losing the source trail.

- Java 21, Spring Boot 3.4, Spring AI core interfaces, PostgreSQL and pgvector
- Uploads text, source/configuration files, Markdown and text-based PDFs; parses and chunks documents for background embedding
- Retrieves user-scoped document chunks and returns answers with citations
- JWT authentication, saved conversations, rolling per-user request quota, and ingestion retry/recovery
- Local deterministic providers work without an external API key; optional OpenAI-compatible providers are supported
- Docker Compose, Flyway migrations, Maven wrapper, Swagger UI, Actuator and GitHub Actions CI
- Current boundaries: no Redis/Kafka, multi-replica ingestion, OCR, streaming responses, automatic Git crawling or production hardening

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
