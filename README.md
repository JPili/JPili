# Joshua Pili

**Senior Full-Stack & AI Systems Engineer** · Manila, Philippines (UTC+8)  
Dual EU (Spanish) & Filipino Citizen · Independent B2B Contractor · Daily US EST (`08:00–12:00`), UK GMT (`09:00–16:00`) & EU CET (`08:00–17:00`) Overlap

Senior Full-Stack & AI Systems Engineer (8+ years production). I build reliable AI agents, idempotent webhook and payment pipelines, B2B internal tools/ERPs, and edge web systems with deterministic guardrails, automated tests, and clean handoff documentation. *(Client ERP and integration repositories are private under NDA; live zero-login interactive demos and clean-room reference architectures are linked below.)*

**Portfolio:** [jpili.github.io](https://jpili.github.io) · **Resume (1-Page PDF):** [View PDF](https://drive.google.com/file/d/1DykXKI2p1Zt-04tCyEcYcCYfjgIcN1PG/view) · **LinkedIn:** [linkedin.com/in/joshua-pili](https://www.linkedin.com/in/joshua-pili) · **Email:** `joshua@statutorytelemetry.com`

---

### Live Zero-Login Interactive Demos & Reference Code

| System | What It Demonstrates | Live Demo / Repo |
| :--- | :--- | :--- |
| **Meridian AI Lead Ops** | Multi-channel Voice/Web/SMS AI qualification on Cloudflare Workers with server-enforced TCPA opt-out & prompt-injection guardrails, verified-vs-inferred fact split, and CRM webhook JSON | [Live Demo](https://ai-lead-ops-demo.statutorytelemetry.workers.dev) · [Source](https://github.com/JPili/ai-lead-ops-agent) |
| **Northwind AI Triage Agent** | Live `gemini-3.6-flash` Cloudflare Worker with automatic `2.5-flash-lite` failover, grounded order/SKU retrieval, strict JSON `responseSchema`, Cache API edge rate limiting, and injection smoke tests | [Live Demo](https://ecom-ai-triage-demo.statutorytelemetry.workers.dev) · [Source](https://github.com/JPili/ecom-ai-triage-agent) |
| **Idempotent Webhook Ledger (Python 3)** | Raw-body constant-time `HMAC-SHA256` verification, transactional `UNIQUE(event_id)` idempotency, finalized-event allowlists, integer-cent balance invariants, and uncertain-write reconciliation | [Python Repo](https://github.com/JPili/idempotent-webhook-ledger) |
| **Crestline 5-Phase B2B UI** | High-density enterprise operational UI built for `100+` user teams with RBAC toggles, Field Diff / Raw JSON inspection, explainable score meters, and permission gating | [Live UI](https://jpili.github.io/demos/cre-intelligence-ui-preview.html) |
| **LedgerCore B2B ERP Mirror** | Brand-scrubbed 6-module Order-to-Cash distribution and billing ERP mirror from a live `$805K+/yr`, `4,200+`-order deployment (serial locks, 30/60/90 aging, 4-role RBAC, CSV/PDF exports) | [Live ERP](https://jpili.github.io/demos/ledgercore-erp-anonymized.html) |

---

### Core Stack

- **AI Agents & Automation:** Claude, Gemini & OpenAI APIs, Structured JSON Tool Calling, Custom MCP Tools, Guardrails & Smoke Evals, n8n, Make, Zapier, Idempotent Webhooks, Retry/Backoff Queues
- **Full-Stack & Backend:** Python 3 (`Pydantic`, `WebSockets`, `httpx`, `Pytest`), TypeScript, JavaScript (`Node.js`), Next.js, React, PHP 8.3, Cloudflare Workers & KV, Supabase (`PostgreSQL`, `Auth`, `RLS`), MySQL, Stripe, Shopify, WooCommerce
- **Testing & Infrastructure:** Playwright Chromium E2E, Pytest, GitHub Actions CI/CD, Docker, GCP, Linux/systemd, Email Auth (`SPF`, `DKIM`, `DMARC`, `MTA-STS`)
