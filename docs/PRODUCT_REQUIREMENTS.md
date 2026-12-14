# Product Requirements — Agent Cost Intelligence

**Status:** Draft v0.1 (2026-12-14) · No customer interviews yet — assumptions below must be validated.

## 1. Problem statement

Startups building on LLMs pay per token, but spend is reported per API key or per model. Teams running agents and multi-step workflows cannot see which agent, workflow, customer or outcome generated the cost, so they cannot price their own product, catch runaway agents, or judge whether a cheaper model would be good enough.

## 2. Target users

| Persona | Need |
|---|---|
| **Founding / AI engineer** at an early-stage startup | See cost per agent and workflow without building internal tooling |
| **Engineering lead / CTO** | Budget control, alerts, spend trends |
| **Founder / finance** | Cost per customer and per outcome to inform pricing |

## 3. Assumptions to validate

- A1. Teams use OpenAI and/or Anthropic directly (not only via a framework that hides usage).
- A2. Teams will add a few lines of SDK code if setup takes under ~15 minutes.
- A3. Per-agent / per-workflow attribution is more valuable than per-model totals they already get from providers.
- A4. Tracking must add negligible latency and must never break the host application.

## 4. Goals and non-goals

**Goals (MVP)**
- G1. Accurate, auditable cost for every tracked LLM call.
- G2. Attribution by agent, workflow, user/customer and custom tags.
- G3. Analytics: cost over time, by model, by agent, by workflow.
- G4. Simple setup via a Python SDK.

**Non-goals (MVP)**
- Hosting or serving models.
- Prompt management or evaluation platform.
- Providers other than OpenAI and Anthropic.
- Billing end customers on the user's behalf.

## 5. MVP functional requirements

| ID | Requirement | Milestone |
|---|---|---|
| FR-1 | Calculate cost from token usage (input, output, cached) using versioned provider pricing | M1 |
| FR-2 | Extract token usage from OpenAI and Anthropic responses (including streaming) into one internal schema | M2 |
| FR-3 | SDK wraps provider clients, records usage, latency, model, status and attribution tags | M3 |
| FR-4 | SDK never raises into or blocks the host application if tracking fails | M3 |
| FR-5 | Backend ingests events per tenant, authenticated by API key | M4 |
| FR-6 | Ingestion is idempotent (retried events are not double-counted) | M4 |
| FR-7 | Analytics API: cost aggregated by time, model, agent, workflow | M5 |
| FR-8 | Dashboard visualising FR-7 | M6 |

## 6. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | Cost calculations are deterministic and reproducible from stored inputs + pricing version |
| NFR-2 | Monetary values never use binary floating point |
| NFR-3 | Tenant data is isolated; no cross-tenant reads |
| NFR-4 | API keys and secrets never logged or committed |
| NFR-5 | SDK overhead target to be measured and set in M3 (no number claimed yet) |

## 7. Success criteria (to be measured, not assumed)

- Cost calculation matches provider invoice/usage dashboard for a test workload.
- A new developer integrates the SDK following only the docs.
- Measured SDK overhead per call is recorded in the test report.

## 8. Open questions

- How to define a "successful outcome" generically (cost per outcome)?
- How to handle provider price changes for historical data?
- Self-hosted vs SaaS-only for privacy-sensitive startups?
