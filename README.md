# Joshua Pili

**AI Systems, Solutions & Product Deployment Engineer** · Turning operational, compliance, and reconciliation rules into fail-closed production systems verified by automated tests, ledger checks, and reversible rollbacks. Sole owner of a 17-module B2B ERP (1,350+ commits), AI approval gateways, live customer-ops sandboxes, audit ledgers, and merged OSS.

Manila, Philippines (UTC+8 · EU & PH Citizen · CH FMPA & EU, No Sponsorship) · Open to **Full-Time Remote, Salaried EOR & B2B** · Overlap: **APAC (UTC+8)**, **EU CET (08:00-17:00)**, **UK GMT (09:00-16:00)**, **US EST (08:00-12:00)**.

[Portfolio & Notes][portfolio] · [Resume (Web)][resume] · [1-Page PDF][resume-pdf] · [ERP UI Mirror][demo-erp] · [LinkedIn][linkedin] · [joshua@statutorytelemetry.com](mailto:joshua@statutorytelemetry.com)

---

## Production Systems, AI Guardrails & Live Sandboxes

**17-Module B2B Order-to-Cash ERP** (`Jul 2025 - Nov 2026` · Private Repo · [UI Mirror (6 of 17)][demo-erp] · [Note][note-erp]) - Sole commercial owner (1,350+ commits; PHP 8.3, MySQL, JS, Microsoft Graph X.509 OAuth 2.0): row-locked supplier serials, order-date 30/60/90-day AR/SOA aging with post-dated checks, 8 MiB chunked SharePoint sync, streaming keyset backups, 4-role RBAC, reversible JSON rollbacks, PHPUnit/Jest/Playwright CI.

Live zero-login consoles and customer-ops AI sandboxes run on synthetic zero-PII fixtures behind Cloudflare Workers:

| Repository | Stack | Verified Controls |
| :--- | :--- | :--- |
| **[actguard][repo-actguard]**<br>[![CI][badge-actguard]][ci-actguard]<br>[Console][demo-actguard] · [Note][note-suite] | TS 5.7, Next.js 15, Go 1.27, PG 16, Workers | Fail-closed AI/MCP smuggling & test-mode Stripe (`whsec_test_*`, +/-300s) gateway: four-eyes SQL RBAC, `ON CONFLICT` idempotency, `SKIP LOCKED` lease fencing, `NEEDS_RECONCILIATION` quarantine, OIDC JWKS, `@jpili/actguard` SDK/CLI/GH Action (50-goroutine PG 16 `-race`, Vitest, Playwright; 5/5 CI) |
| **[ecom-agent-orchestrator][repo-orch]**<br>[![CI][badge-orch]][ci-orch]<br>[Sandbox][demo-orch] | Workers, JS, Gemini Flash | Post-LLM allowlists, single-use `HMAC-SHA256` write approvals, HTTP 429 backoff (35/35 smoke checks) |
| **[ai-lead-ops-agent][repo-lead]**<br>[![CI][badge-lead]][ci-lead]<br>[Sandbox][demo-lead] | Workers, JS, Gemini Flash | Pre-LLM TCPA opt-out & injection gates, model failover, verified-vs-inferred facts (9/9 test suites) |
| **[ecom-ai-triage-agent][repo-triage]**<br>[![CI][badge-triage]][ci-triage]<br>[Sandbox][demo-triage] | Workers, JS, Gemini Flash | Pre-LLM injection refusals, anti-leakage order grounding, post-LLM guards, webhook JSON (11/11 groups) |

## Open-Source Contributions

- **Merged:**
  - [tensorpass/aiconnect#7][pr-aiconnect] - PHP 8.3 / WordPress MCP HTML-to-text block-tag spacing fix (`plain_text()`, 12 PHP tests).
  - [dreamshiftdev/dreamshift#3158][pr-dreamshift] (co-authored from [#2530][pr-dreamshift-orig]) - Node.js Gmail reply fix keeping commas inside RFC 2047 encoded sender names as one recipient (`kit/lib/inboxsync.mjs`).
- **Open (under review):**
  - [open-finance-ai/financy#55][pr-financy] - Optional `idempotencyKey` support and header validation on local MCP draft tools.
  - [crawl4ai-cloud/crawl4ai-sdk#13][pr-crawl4ai] - Optional `Idempotency-Key` header support on `POST /tools/batch`.

## Verifiable Systems, Audit Controls & Engineering Depth

Live consoles run on synthetic zero-PII fixtures behind Cloudflare Workers; Kubernetes (`kind` pod-kill), OpenTofu (`tofu test` / `tflint` / `checkov`), and `k6` suites are CI/IaC-verified in GitHub Actions.

| Repository | Stack | Verified Controls |
| :--- | :--- | :--- |
| **[veriledger][repo-veriledger]**<br>[![CI][badge-veriledger]][ci-veriledger]<br>[Console][demo-veriledger] · [Note][note-suite-vl] | Rust (musl), Axum, Tonic gRPC, PG 16, Kafka | Checked `i64` double-entry + SHA-256 Merkle chain (10k Proptest), Kafka re-hydrator, synthetic Peppol BIS 3.0 / EU ViDA / JP-PINT checks (Criterion `27.9 us` append, `7.53 ms` 1k-verify; in-memory/mock-Kafka `459.9 req/s`, `12.3 ms` p50, `11.2-20.3 MB` RSS; 3/3 CI) |
| **[actguard-infra-chaos][repo-chaos]**<br>[![CI][badge-chaos]][ci-chaos]<br>[Console][demo-chaos] · [Note][note-suite-chaos] | Python 3.12 FastAPI, Next.js 15, Docker, CI/IaC | Non-LLM fault harness (pure-HTTP OTLP), live W3C Trace Waterfall, 512 MB Render image & CI soak, CI/IaC-verified 3-node `kind` Helm v3 pod-kill, GCP/AWS OpenTofu & `k6` (8/8 CI) |
| **[idempotent-webhook-ledger][repo-wh]**<br>[![CI][badge-wh]][ci-wh]<br>[Note][note-wh] | Python 3 stdlib, SQLite | Clean-room payment webhook & integer-cent ledger: raw-body `HMAC-SHA256`, replay windows, `UNIQUE(event_id)` dedup, timeout recovery (24/24 CI, Python 3.10-3.13) |

- **Real-Time Python Streaming Client** (`Nov 2026 - Present` · Python 3, `asyncio`, `httpx`, Gemini Live): Dual-channel 16 kHz PipeWire audio + change-gated screen client, drop-oldest queues, RMS VAD, session resumption, dual-model failover, 13 Pytest modules. [Note][note-stream]

- **Edge DNS & Email Auth Diagnostics** (`Nov 2026 - Present` · Workers, JS, DoH, Playwright): Wave-batched DoH worker (300s cache) checking SPF budgets, MX, DMARC, and MTA-STS across 44 platforms with `mta-sts.*` host isolation and 3-tier Playwright CI (71/71 local + 4/4 live E2E). [Note][note-dns]

## Core Capabilities & Technical Stack

- **AI Governance, Guardrails & Live Sandboxes:** Fail-closed approvals, four-eyes SQL RBAC, stop-ship crash quarantine, Model Context Protocol (MCP) guards, pre-LLM TCPA/injection gates, Gemini API (Live & Flash failover), single-use `HMAC-SHA256` write approvals.

- **Full-Stack Delivery, B2B ERP & Operational APIs:** TypeScript 5.7 / JS (Next.js 15, React 19, Node.js), Python 3.12 (`FastAPI`, `Pydantic v2`, `asyncio`, `httpx`), PHP 8.3 / WordPress, Cloudflare Workers / DO, B2B Order-to-Cash ERP (serials, AR/SOA aging, JSON rollbacks), Microsoft Graph (X.509 OAuth 2.0), OAuth 2.0 / OIDC, DoH.

- **Ledgers, Verification Controls & Cloud/CI Depth:** PostgreSQL 16 / Neon, MySQL, SQLite, Go 1.27 (`ConnectRPC`, `pgx/v5`), Rust (`Axum`, `Tonic` gRPC), SHA-256 Merkle ledgers, Peppol BIS 3.0 / EU ViDA / JP-PINT, Kafka / Redpanda, test-mode Stripe HMAC (`whsec_test_*`), OpenTelemetry (W3C Trace Waterfall), Docker, CI/IaC (Helm v3, `kind`, OpenTofu 1.8+, `k6`), Playwright, Vitest, Pytest, Proptest, PHPUnit, Jest.

[portfolio]: https://jpili.github.io/
[resume]: https://jpili.github.io/resume.html
[resume-pdf]: https://jpili.github.io/Joshua_Pili_Resume.pdf
[linkedin]: https://www.linkedin.com/in/joshua-pili

[demo-erp]: https://jpili.github.io/demos/ledgercore-erp-anonymized.html
[note-erp]: https://jpili.github.io/notes/b2b-erp.html

[repo-actguard]: https://github.com/JPili/actguard
[demo-actguard]: https://actguard-console.basespan.workers.dev
[badge-actguard]: https://github.com/JPili/actguard/actions/workflows/ci.yml/badge.svg
[ci-actguard]: https://github.com/JPili/actguard/actions/workflows/ci.yml

[repo-orch]: https://github.com/JPili/ecom-agent-orchestrator
[demo-orch]: https://ecom-agent-orchestrator-demo.statutorytelemetry.workers.dev
[badge-orch]: https://github.com/JPili/ecom-agent-orchestrator/actions/workflows/ci.yml/badge.svg
[ci-orch]: https://github.com/JPili/ecom-agent-orchestrator/actions/workflows/ci.yml

[repo-lead]: https://github.com/JPili/ai-lead-ops-agent
[demo-lead]: https://ai-lead-ops-demo.statutorytelemetry.workers.dev
[badge-lead]: https://github.com/JPili/ai-lead-ops-agent/actions/workflows/ci.yml/badge.svg
[ci-lead]: https://github.com/JPili/ai-lead-ops-agent/actions/workflows/ci.yml

[repo-triage]: https://github.com/JPili/ecom-ai-triage-agent
[demo-triage]: https://ecom-ai-triage-demo.statutorytelemetry.workers.dev
[badge-triage]: https://github.com/JPili/ecom-ai-triage-agent/actions/workflows/ci.yml/badge.svg
[ci-triage]: https://github.com/JPili/ecom-ai-triage-agent/actions/workflows/ci.yml

[pr-aiconnect]: https://github.com/tensorpass/aiconnect/pull/7
[pr-dreamshift]: https://github.com/dreamshiftdev/dreamshift/pull/3158
[pr-dreamshift-orig]: https://github.com/dreamshiftdev/dreamshift/pull/2530
[pr-financy]: https://github.com/open-finance-ai/financy/pull/55
[pr-crawl4ai]: https://github.com/crawl4ai-cloud/crawl4ai-sdk/pull/13

[repo-veriledger]: https://github.com/JPili/veriledger
[demo-veriledger]: https://veriledger-edge.basespan.workers.dev
[badge-veriledger]: https://github.com/JPili/veriledger/actions/workflows/ci.yml/badge.svg
[ci-veriledger]: https://github.com/JPili/veriledger/actions/workflows/ci.yml

[repo-chaos]: https://github.com/JPili/actguard-infra-chaos
[demo-chaos]: https://actguard-infra-chaos-edge.basespan.workers.dev
[badge-chaos]: https://github.com/JPili/actguard-infra-chaos/actions/workflows/ci.yml/badge.svg
[ci-chaos]: https://github.com/JPili/actguard-infra-chaos/actions/workflows/ci.yml

[repo-wh]: https://github.com/JPili/idempotent-webhook-ledger
[note-wh]: https://jpili.github.io/notes/idempotent-webhooks.html
[badge-wh]: https://github.com/JPili/idempotent-webhook-ledger/actions/workflows/ci.yml/badge.svg
[ci-wh]: https://github.com/JPili/idempotent-webhook-ledger/actions/workflows/ci.yml

[note-suite]: https://jpili.github.io/notes/distributed-systems-suite.html
[note-suite-vl]: https://jpili.github.io/notes/distributed-systems-suite.html#veriledger
[note-suite-chaos]: https://jpili.github.io/notes/distributed-systems-suite.html#chaos-iac
[note-stream]: https://jpili.github.io/notes/python-realtime-streaming.html
[note-dns]: https://jpili.github.io/notes/edge-dns-engine.html
