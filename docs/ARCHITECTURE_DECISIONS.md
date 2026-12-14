# Architecture Decision Records

Each record: Context → Options → Decision → Consequences. Status is `Accepted`, `Proposed` or `Superseded`.

---

## ADR-001: Monorepo for SDK, backend and frontend

- **Date:** 2026-12-14 · **Status:** Accepted
- **Context:** The SDK and backend share the event schema and pricing model, which will change frequently early on.
- **Options:** (a) Separate repos for SDK, backend, frontend; (b) single monorepo.
- **Decision:** (b) Monorepo with `sdk/`, `backend/`, `frontend/`.
- **Consequences:** One PR can change schema on both sides; one place to review. CI must run only the relevant parts per change. The SDK can be split into its own repo if published to PyPI later.

## ADR-002: Initial technology stack and modular monolith

- **Date:** 2026-12-14 · **Status:** Accepted (agreed before repo creation)
- **Context:** Single developer, early product, need for fast iteration and portfolio clarity.
- **Decision:** Python + FastAPI backend, PostgreSQL, Next.js + TypeScript frontend, modular monolith, OpenAI and Anthropic first, Python SDK before gateway, OpenTelemetry-compatible telemetry, Docker.
- **Rejected for now:** microservices, Redis, Kafka, Kubernetes, vector databases — none has a demonstrated requirement yet. Each needs its own ADR before introduction.
- **Consequences:** Simple deployment and debugging. Module boundaries inside the monolith must be kept clean so parts can be extracted if load requires it.

## ADR-003: Personal learning records kept outside this repo

- **Date:** 2026-12-14 · **Status:** Accepted
- **Context:** This repo is intended to be public. Learning scores and weak areas are personal.
- **Decision:** Learning progress lives in a separate private repo. This repo will hold only `LEARNING_ROADMAP.md` (feature → skills mapping) when it has content.
- **Consequences:** Public repo stays product-focused; learning tracking must be kept in sync manually.
