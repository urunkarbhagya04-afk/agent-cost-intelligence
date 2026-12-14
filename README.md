# Agent Cost Intelligence (ACI)

Cost tracking, attribution and optimisation for AI agents and LLM-powered workflows.

> **Status: early development.** Nothing is implemented yet. This README only describes what is planned; features will be listed as available once they are built and tested.

## The problem

AI startups running agents and multi-step LLM workflows often can't answer basic questions:

- Which agent, workflow or customer is driving our LLM bill?
- What does one *successful* outcome actually cost us?
- Would a cheaper model work just as well for this step?
- Are we about to exceed our budget this month?

Provider dashboards show spend per API key or per model, not per agent, workflow or business outcome.

## Planned approach

- **Python SDK** that wraps OpenAI and Anthropic clients and records token usage, latency, errors and attribution tags (agent, workflow, user).
- **Deterministic cost engine** driven by versioned, provider-specific pricing.
- **Backend** (FastAPI + PostgreSQL) that ingests events and serves analytics.
- **Dashboard** (Next.js) for cost per agent / workflow / outcome.
- Later: tracing, budgets and alerts, optimisation recommendations, an OpenAI-compatible gateway.

## Repository layout

```
sdk/        Python SDK            (milestone 1–3)
backend/    FastAPI service       (milestone 4+, not yet created)
frontend/   Next.js dashboard     (milestone 6+, not yet created)
docs/       product and architecture documentation
```

## Documentation

- [Product requirements](docs/PRODUCT_REQUIREMENTS.md)
- [Architecture decisions](docs/ARCHITECTURE_DECISIONS.md)
- [Implementation diary](docs/IMPLEMENTATION_DIARY.md)
