# Joshua Pili

**Full-Stack, Distributed Systems & Applied AI Engineer** · Built a live three-repository distributed systems suite in Go, Rust, TypeScript, and Python (`ActGuard`, `VeriLedger`, `ActGuard-Infra-Chaos`), owned a 17-module production B2B Order-to-Cash ERP (1,350+ commits), and shipped CI-verified edge sandboxes and merged OSS.

Manila, Philippines (UTC+8 · EU/EEA & PH citizen) · Open to **Full-Time Remote, Salaried EOR & B2B** · Overlap: **APAC (UTC+8)**, **EU CET (08:00-17:00)**, **UK GMT (09:00-16:00)**, **US EST (08:00-12:00)**.

[Portfolio & Notes][portfolio] · [Resume (Web)][resume] · [1-Page PDF][resume-pdf] · [LinkedIn][linkedin] · [joshua@statutorytelemetry.com](mailto:joshua@statutorytelemetry.com)

---

## Flagship Public Repositories

Live consoles run on synthetic zero-PII fixtures behind Cloudflare Workers; Kubernetes (`kind` pod-kill), OpenTofu (`tofu test` / `tflint` / `checkov`), and `k6` suites are CI/IaC-verified in GitHub Actions; the Python webhook ledger is clean-room stdlib code.

| Repository | Stack | What It Proves | Live / Note |
| :--- | :--- | :--- | :--- |
| **[actguard][repo-actguard]**<br>[![CI][badge-actguard]][ci-actguard] | Go 1.27, PG 16, TS 5.7, Next.js 15, MCP, Workers, OTel | Fail-closed AI action control plane: `ON CONFLICT` idempotency, `SKIP LOCKED` lease fencing, crash quarantine, SQL four-eyes RBAC, MCP smuggling guard, test-mode Stripe HMAC (+/-300s replay window), OIDC JWKS, 50-goroutine PG16 `-race` / Vitest / Playwright (5/5 CI) | [Console][demo-actguard] · [Note][note-suite] |
| **[veriledger][repo-veriledger]**<br>[![CI][badge-veriledger]][ci-veriledger] | Rust (musl), Tonic gRPC, Axum, PG 16, Kafka, Next.js 15 | Static-musl (non-root distroless) checked `i64` double-entry + SHA-256 Merkle chain (10k-case Proptest), Kafka/Redpanda outbox, Peppol/EU ViDA/JP-PINT XML validator (Criterion: `27.9 us` append, `7.53 ms` 1k-verify; in-memory + mock-Kafka bench: `459.9 req/s`, `12.3 ms` p50, `11.2-20.3 MB` RSS; 3/3 CI) | [Console][demo-veriledger] · [Note][note-suite-vl] |
| **[actguard-infra-chaos][repo-chaos]**<br>[![CI][badge-chaos]][ci-chaos] | Python 3.12 FastAPI, Docker, Helm v3, OpenTofu, k6, Next.js 15 | Exogenous chaos engine (pure-HTTP OTLP), multi-target Docker build (3-process `512 MB` Render image & `512 MB` / `0.1` vCPU CI soak), W3C Trace Waterfall UI, CI/IaC-verified 3-node `kind` pod-kill chaos & GCP/AWS OpenTofu modules (8/8 CI) | [Console][demo-chaos] · [Note][note-suite-chaos] |
| **[ecom-agent-orchestrator][repo-orch]**<br>[![CI][badge-orch]][ci-orch] | Workers, JS, Gemini | Post-LLM allowlist, single-use `HMAC-SHA256` write approvals, HTTP 429 retry backoff, 35/35 smoke checks | [Sandbox][demo-orch] |
| **[idempotent-webhook-ledger][repo-wh]**<br>[![Python CI][badge-wh]][ci-wh] | Python 3, SQLite | Raw-body `HMAC-SHA256` + replay window, `UNIQUE(event_id)` dedup, integer-cent ledger, timeout recovery, 24/24 CI tests | [Note][note-wh] |
| **[ai-lead-ops-agent][repo-lead]**<br>[![CI][badge-lead]][ci-lead] | Workers, JS, Gemini | Pre-LLM TCPA opt-out & prompt-injection gate, automatic model failover, verified-vs-inferred facts, 9/9 tests | [Demo][demo-lead] |
| **[ecom-ai-triage-agent][repo-triage]**<br>[![CI][badge-triage]][ci-triage] | Workers, JS, Gemini | Anti-leakage order grounding, pre/post-LLM policy guards, structured webhook JSON, 11/11 test groups | [Demo][demo-triage] |

## Open-Source Contributions

- **Merged:**
  - [tensorpass/aiconnect#7][pr-aiconnect] - PHP 8.3 / WordPress MCP HTML-to-text spacing fix (`plain_text()`, 12 PHP tests).
  - [taskdeskdev/taskdesk#3158][pr-taskdesk] (co-authored from [#2530][pr-taskdesk-orig]) - Node.js Gmail reply fix keeping commas inside RFC 2047 encoded sender names as one recipient (`kit/lib/inboxsync.mjs`).
- **Open (under review):**
  - [open-finance-ai/financy#55][pr-financy] - Optional `idempotencyKey` support and header validation on local MCP draft tools.
  - [crawl4ai-cloud/crawl4ai-sdk#13][pr-crawl4ai] - Optional `Idempotency-Key` header support on `POST /tools/batch`.

## Production Systems & Engineering Notes

Alongside the Idempotent Payment Webhooks note in the table above, these write-ups cover the three-repo distributed systems suite and private production systems (client repos stay private for confidentiality).

- **Fail-Closed Distributed Systems Suite** (`ActGuard`, `VeriLedger`, `ActGuard-Infra-Chaos` · Go 1.27, Rust, Python 3.12, PG16, gRPC, Kafka, Helm v3, OpenTofu): Cross-repo invariants covering `SKIP LOCKED` lease fencing, four-eyes SQL RBAC, checked `i64` SHA-256 Merkle chaining, Kafka tail-50 re-hydration, zero-wake Cloudflare Workers snapshots, consolidated 512 MB Render topology, and CI-verified `kind` pod-kill and GCP/AWS OpenTofu. [Engineering Note][note-suite]

- **B2B Order-to-Cash ERP** (`Jul 2025 - Nov 2026` · PHP 8.3, MySQL, JS, Microsoft Graph): 17-module ERP (1,350+ commits) with row-locked supplier-scoped SI/CR/DR serials, order-date 30/60/90-day AR/SOA aging with PDCs, chunked Graph sync, reversible JSON rollback logs, and streaming keyset backups. [Engineering Note][note-erp] · [UI Mirror][demo-erp]

- **Real-Time Python Streaming Client** (`Nov 2026 - Present` · Python 3, `asyncio`, `httpx`, Gemini Live): Dual-channel 16 kHz PipeWire PCM audio and change-gated screen client with bounded drop-oldest queues, RMS hybrid VAD, session resumption, dual-model failover, and 13 Pytest modules. [Engineering Note][note-stream]

- **Edge DNS & Email Auth Diagnostics** (`Nov 2026 - Present` · Cloudflare Workers, JS, DoH, Playwright): Wave-batched recursive DoH worker (300s cache) checking SPF budgets, MX, DMARC alignment, and MTA-STS across 44 sender platforms with host isolation and 3-tier Playwright CI (71/71 local + 4/4 live E2E). [Engineering Note][note-dns]

## Core Stack

- **Languages, APIs & Applied AI:** Go 1.27 (`ConnectRPC`, `pgx/v5`), Rust (`Axum`, `Tonic` HTTP/2 gRPC), TypeScript 5.7 / JavaScript (Node.js, Next.js 15, React 19), Python 3.12 (`FastAPI`, `Pydantic v2`, `asyncio`, `httpx`), PHP 8.3, WordPress, Gemini API (Live & Flash failover), Model Context Protocol (MCP), single-use `HMAC-SHA256` approval flows
- **Data, Messaging & Observability:** PostgreSQL 16 / Neon (`ON CONFLICT`, `SKIP LOCKED`, SQL four-eyes RBAC), MySQL / MariaDB, SQLite, Apache Kafka / Redpanda (`rskafka`, Karapace, transactional outbox), SHA-256 Merkle audit ledgers, Peppol BIS 3.0 / EU ViDA / JP-PINT validation, OpenTelemetry (pure-HTTP OTLP, W3C Trace Waterfall)
- **Cloud, IaC, Security & QA:** Docker (distroless & consolidated images), Kubernetes (Helm v3, 3-node `kind` chaos CI), OpenTofu 1.8+ / Terraform (GCP Cloud Run & AWS IaC), Cloudflare Workers & Durable Objects, GitHub Actions CI, OAuth 2.0 / OIDC JWKS, test-mode Stripe HMAC webhooks, Microsoft Graph API, Playwright, Vitest, Pytest, Proptest, k6, PHPUnit, Jest

[portfolio]: https://jpili.github.io/
[resume]: https://jpili.github.io/resume.html
[resume-pdf]: https://jpili.github.io/Joshua_Pili_Resume.pdf
[linkedin]: https://www.linkedin.com/in/joshua-pili

[repo-actguard]: https://github.com/JPili/actguard
[demo-actguard]: https://actguard-console.basespan.workers.dev
[badge-actguard]: https://github.com/JPili/actguard/actions/workflows/ci.yml/badge.svg
[ci-actguard]: https://github.com/JPili/actguard/actions/workflows/ci.yml

[repo-veriledger]: https://github.com/JPili/veriledger
[demo-veriledger]: https://veriledger-edge.basespan.workers.dev
[badge-veriledger]: https://github.com/JPili/veriledger/actions/workflows/ci.yml/badge.svg
[ci-veriledger]: https://github.com/JPili/veriledger/actions/workflows/ci.yml

[repo-chaos]: https://github.com/JPili/actguard-infra-chaos
[demo-chaos]: https://actguard-infra-chaos-edge.basespan.workers.dev
[badge-chaos]: https://github.com/JPili/actguard-infra-chaos/actions/workflows/ci.yml/badge.svg
[ci-chaos]: https://github.com/JPili/actguard-infra-chaos/actions/workflows/ci.yml

[repo-orch]: https://github.com/JPili/ecom-agent-orchestrator
[demo-orch]: https://ecom-agent-orchestrator-demo.statutorytelemetry.workers.dev
[badge-orch]: https://github.com/JPili/ecom-agent-orchestrator/actions/workflows/ci.yml/badge.svg
[ci-orch]: https://github.com/JPili/ecom-agent-orchestrator/actions/workflows/ci.yml

[repo-wh]: https://github.com/JPili/idempotent-webhook-ledger
[note-wh]: https://jpili.github.io/notes/idempotent-webhooks.html
[badge-wh]: https://github.com/JPili/idempotent-webhook-ledger/actions/workflows/ci.yml/badge.svg
[ci-wh]: https://github.com/JPili/idempotent-webhook-ledger/actions/workflows/ci.yml

[repo-lead]: https://github.com/JPili/ai-lead-ops-agent
[demo-lead]: https://ai-lead-ops-demo.statutorytelemetry.workers.dev
[badge-lead]: https://github.com/JPili/ai-lead-ops-agent/actions/workflows/ci.yml/badge.svg
[ci-lead]: https://github.com/JPili/ai-lead-ops-agent/actions/workflows/ci.yml

[repo-triage]: https://github.com/JPili/ecom-ai-triage-agent
[demo-triage]: https://ecom-ai-triage-demo.statutorytelemetry.workers.dev
[badge-triage]: https://github.com/JPili/ecom-ai-triage-agent/actions/workflows/ci.yml/badge.svg
[ci-triage]: https://github.com/JPili/ecom-ai-triage-agent/actions/workflows/ci.yml

[pr-aiconnect]: https://github.com/tensorpass/aiconnect/pull/7
[pr-taskdesk]: https://github.com/taskdeskdev/taskdesk/pull/3158
[pr-taskdesk-orig]: https://github.com/taskdeskdev/taskdesk/pull/2530
[pr-financy]: https://github.com/open-finance-ai/financy/pull/55
[pr-crawl4ai]: https://github.com/crawl4ai-cloud/crawl4ai-sdk/pull/13

[note-suite]: https://jpili.github.io/notes/distributed-systems-suite.html
[note-suite-vl]: https://jpili.github.io/notes/distributed-systems-suite.html#veriledger
[note-suite-chaos]: https://jpili.github.io/notes/distributed-systems-suite.html#chaos-iac
[note-erp]: https://jpili.github.io/notes/b2b-erp.html
[demo-erp]: https://jpili.github.io/demos/ledgercore-erp-anonymized.html
[note-stream]: https://jpili.github.io/notes/python-realtime-streaming.html
[note-dns]: https://jpili.github.io/notes/edge-dns-engine.html
