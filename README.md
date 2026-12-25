# Joshua Pili

**AI Systems, Distributed Backend & Product Deployment Engineer** · Building fail-closed AI control planes, formally verified Rust audit ledgers, real-time WebRTC voice telemetry, and production B2B systems backed by signed GCP benchmarks and green CI.

Manila, Philippines (UTC+8) · **Spanish (EU) & PH Citizen · Right to work in Switzerland & the EU** · Open to **Full-Time Remote, Salaried EOR & B2B** · Overlap: **APAC (UTC+8)**, **EU CET (08:00-17:00)**, **UK GMT (09:00-16:00)**, **US EST (08:00-12:00)**.

[Portfolio & Notes][portfolio] · [Resume (Web)][resume] · [1-Page PDF][resume-pdf] · [ERP UI Mirror][demo-erp] · [ERP Strangler][demo-strangler] · [LinkedIn][linkedin] · [joshua@statutorytelemetry.com](mailto:joshua@statutorytelemetry.com)

---

## Live Verification Consoles (Distributed Systems Suite)

Zero-login consoles run on synthetic zero-PII fixtures across Cloudflare Workers (`GlobalGateDO` SQLite), Neon PG 16, Google Cloud Run, LiveKit Cloud Build Free, and Cloud Run Job `NVIDIA L4`, paired with SHA-256 signed multi-silicon benchmarks (`c3`, `n2` KVM, `e2`, `L4`).

| System | Stack | Verified Controls & Signed Benchmarks |
| :--- | :--- | :--- |
| **[actguard][repo-actguard]** (`D1`)<br>[![CI][badge-actguard]][ci-actguard]<br>[Console][demo-actguard] · [Note][note-suite] | Go 1.27, PG 16, TS 5.7, Next.js 15, Cloud Run, Workers | Fail-closed AI/MCP (`-32003`) & Stripe HMAC (`whsec_test_*`) gateway: SQL four-eyes RBAC, `ON CONFLICT` / `SKIP LOCKED` lease fencing, `NEEDS_RECONCILIATION` quarantine, OIDC JWKS, TLA+, Go fuzzing, Trivy (`CVE-2026-37236` fixed).<br>**Signed GCP (`6/6` CI):** `1,900.68 RPS` `k6` (`3.47 ms` p50, `0%` err); `wazero` WASI `0.16 ms` & Temporal `0.48 ms` vs Firecracker KVM `240.84 ms` kernel+init (`243.23 ms` spawn-to-userspace). |
| **[veriledger][repo-veriledger]** (`D2`)<br>[![CI][badge-veriledger]][ci-veriledger]<br>[Console][demo-veriledger] · [Note][note-suite-vl] | Rust (musl + WASM), Axum, Tonic gRPC, PG 16, Kafka, ClickHouse | Checked `i64` double-entry + SHA-256 Merkle chain, AWS Kani (`4` proofs + `3` mutation kills in `85s`), `127 KB` gzip WASM verifier, ClickHouse sink CI, Base-Sepolia USDC `*/15` cron, Peppol / EU ViDA / JP-PINT / ISO 20022 `pacs.008` / Swiss QR-bill.<br>**Signed GCP (`6/6` CI):** `c3` musl `797,873 ops/s` append, `1.49M entries/s` verify, `479.8k/s` QR-bill, `85.7k/s` `pacs.008`, `48.4k/s` USDC; `637.1 RPS` `k6`. |
| **[actguard-infra-chaos][repo-chaos]** (`D3`)<br>[![CI][badge-chaos]][ci-chaos]<br>[Console][demo-chaos] · [Note][note-suite-chaos] | Python 3.12 FastAPI, `chDB`, Next.js 15, Helm v3, `kind`, OpenTofu | Exogenous non-LLM fault harness (pure-HTTP OTLP, `0` `grpcio`), W3C Trace Waterfall, embedded `chDB` `Q1..Q4` on Cloud Run, Hypothesis RLVR, CI/IaC 3-node `kind` Helm v3 pod-kill & GCP/AWS/`U4` OpenTofu.<br>**Signed GCP (`8/8` CI):** ClickHouse local `69,917` OTel spans in `27.9 ms`; `NVIDIA L4` `Qwen2.5-1.5B-Instruct` `31.57 ms` p50 TTFT, `33.67 tok/s`. |
| **[turnbench-rtc][repo-turnbench]** (`D4`)<br>[![CI][badge-turnbench]][ci-turnbench]<br>[Console][demo-turnbench] | Next.js 15, TS 5.7, WebRTC, `AudioWorklet`, LiveKit SFU, Workers | LiveKit SFU JWT token gate (`45s` TTL, `3/hr/IP`, `25/day`) with HTTP `200` browser `pc1 <-> pc2` ICE loopback fallback, `AudioWorklet` barge-in probe, `Bounded maxsize=80 Drop-Oldest` queue lab, `go_away` rotation.<br>**Signed GCP (`3/3` CI):** `NVIDIA L4` `Kokoro-82M` `91.47 ms` p50, `faster-whisper/small.en` `114.75 ms` p50, `206.38 ms` p50 E2E. |

## Commercial B2B ERP & Live PHP-to-Go Strangler Canary

- **17-Module B2B Order-to-Cash ERP** (`Jul 2025 - Nov 2026` · Confidential B2B Client · Private Repo · `1,356 commits` · [UI Mirror (6 of 17)][demo-erp] · [Note][note-erp]) - Sole commercial owner across PHP 8.3, MySQL, JavaScript, and Microsoft Graph (`X.509` OAuth 2.0 `8 MiB` chunked SharePoint archiving): row-locked supplier booklet serials, order-date 30/60/90-day AR/SOA aging with post-dated checks, constant-memory streaming gzipped keyset backups, 4-role RBAC, reversible JSON rollbacks, and PHPUnit/Jest/Playwright CI.
- **ERP Strangler-Fig Canary Router (`D5`)** ([Live Sandbox][demo-strangler] · Go 1.27, PHP 8.3, Cloud Run, Workers) - Live `0%->100%` PHP 8.3 to Go 1.27 shadow-parity router paired with the ERP domain; automatically halts canary traffic on `$0.01` IEEE-754 float drift or concurrent serial races with instant 1-click rollback.

## Open-Source Contributions

- **Merged:**
  - [tensorpass/aiconnect#7][pr-aiconnect] - PHP 8.3 / WordPress MCP HTML-to-text block-tag spacing fix (`plain_text()`, 12 PHP unit tests).
  - [dreamshiftdev/dreamshift#3158][pr-dreamshift] (co-authored from [#2530][pr-dreamshift-orig]) - Node.js Gmail reply fix keeping commas inside RFC 2047 encoded sender names as one recipient (`kit/lib/inboxsync.mjs`).
- **Open (under review):**
  - [elevenlabs/packages#1316][pr-elevenlabs] - TypeScript / Preact fix guarding blocked browser `localStorage` in `@elevenlabs/convai-widget-core` call start and terms acceptance (`conversation.tsx`, `terms.tsx`, 5 Playwright browser tests).
  - [open-finance-ai/financy#55][pr-financy] - Optional `idempotencyKey` support and header validation on local MCP draft tools.
  - [crawl4ai-cloud/crawl4ai-sdk#13][pr-crawl4ai] - Optional `Idempotency-Key` header support on `POST /tools/batch`.

## Secondary Engineering, Edge Tools & Customer-Ops Sandboxes

- **[idempotent-webhook-ledger][repo-wh]** ([CI][ci-wh] · [Note][note-wh]) - Clean-room Python 3 stdlib + SQLite payment webhook and integer-cent ledger: raw-body `HMAC-SHA256`, replay windows, `UNIQUE(event_id)` deduplication, and timeout reconciliation (`24/24` CI, Python 3.10-3.13).
- **Real-Time Python Streaming Client** (`Nov 2026 - Present` · [Note][note-stream]) - Dual-channel 16 kHz PipeWire PCM audio + change-gated screen client on Gemini Live with drop-oldest `asyncio` queues, RMS VAD, session resumption, and dual-model failover (`13` Pytest modules).
- **Edge DNS & Email Auth Diagnostics** (`Nov 2026 - Present` · [Note][note-dns]) - Wave-batched recursive DoH Worker (`300s` edge cache) checking SPF budgets, MX, DMARC, and MTA-STS across 44 platforms with `mta-sts.*` host isolation (`71/71` local + `4/4` live E2E CI).
- **Customer-Ops Gemini Workers Sandboxes:** [ecom-agent-orchestrator][repo-orch] ([Sandbox][demo-orch] · `35/35` smoke, single-use `HMAC-SHA256` write approvals + HTTP 429 backoff) · [ai-lead-ops-agent][repo-lead] ([Sandbox][demo-lead] · `9/9` suites, pre-LLM TCPA & injection gates) · [ecom-ai-triage-agent][repo-triage] ([Sandbox][demo-triage] · `11/11` groups, anti-leakage order grounding & webhook JSON).

## Core Capabilities & Technical Stack

- **Control Planes, Guardrails & Real-Time Voice:** Fail-closed approval gateways, SQL four-eyes RBAC, stop-ship crash quarantine, Model Context Protocol (MCP) guards, `wazero` WASI & Firecracker KVM sandboxing, Temporal replay, WebRTC (`pc1 <-> pc2`), `AudioWorklet`, LiveKit SFU, `NVIDIA L4` GPU inference (`Kokoro-82M`, `faster-whisper`, `Qwen2.5`), Gemini API (Live & Flash failover).
- **Systems Languages, B2B ERP & Edge APIs:** Go 1.27 (`ConnectRPC`, `pgx/v5`), Rust (static musl, `Axum`, `Tonic` gRPC, `wasm-bindgen`), TypeScript 5.7 / Next.js 15 / React 19, Python 3.12 (`FastAPI`, `Pydantic v2`, `asyncio`, `httpx`), PHP 8.3 & MySQL (17-module ERP + PHP-to-Go strangler routing), Cloudflare Workers / Durable Objects, Google Cloud Run, Microsoft Graph (`X.509` OAuth 2.0), OIDC, DNS-over-HTTPS.
- **Ledgers, Formal Verification & Cloud/CI:** PostgreSQL 16 / Neon, SQLite, embedded `chDB` & ClickHouse Parquet analytics, SHA-256 Merkle ledgers, AWS Kani CBMC, TLA+ / TLC, Go fuzzing, Proptest, Hypothesis RLVR, Peppol / EU ViDA / JP-PINT / ISO 20022 / Swiss QR-bill / Base-Sepolia USDC, Apache Kafka, OpenTelemetry, CI/IaC-verified Helm v3 / `kind` / OpenTofu 1.8+ / `k6`, Trivy, Playwright, Vitest, Pytest, PHPUnit, Jest.

[portfolio]: https://jpili.github.io/
[resume]: https://jpili.github.io/resume.html
[resume-pdf]: https://jpili.github.io/Joshua_Pili_Resume.pdf
[linkedin]: https://www.linkedin.com/in/joshua-pili

[demo-erp]: https://jpili.github.io/demos/ledgercore-erp-anonymized.html
[demo-strangler]: https://erp-strangler-demo.statutorytelemetry.workers.dev
[note-erp]: https://jpili.github.io/notes/b2b-erp.html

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

[repo-turnbench]: https://github.com/JPili/turnbench-rtc
[demo-turnbench]: https://turnbench-rtc.basespan.workers.dev
[badge-turnbench]: https://github.com/JPili/turnbench-rtc/actions/workflows/ci.yml/badge.svg
[ci-turnbench]: https://github.com/JPili/turnbench-rtc/actions/workflows/ci.yml

[pr-aiconnect]: https://github.com/tensorpass/aiconnect/pull/7
[pr-dreamshift]: https://github.com/dreamshiftdev/dreamshift/pull/3158
[pr-dreamshift-orig]: https://github.com/dreamshiftdev/dreamshift/pull/2530
[pr-elevenlabs]: https://github.com/elevenlabs/packages/pull/1316
[pr-financy]: https://github.com/open-finance-ai/financy/pull/55
[pr-crawl4ai]: https://github.com/crawl4ai-cloud/crawl4ai-sdk/pull/13

[repo-wh]: https://github.com/JPili/idempotent-webhook-ledger
[ci-wh]: https://github.com/JPili/idempotent-webhook-ledger/actions/workflows/ci.yml
[note-wh]: https://jpili.github.io/notes/idempotent-webhooks.html

[repo-orch]: https://github.com/JPili/ecom-agent-orchestrator
[demo-orch]: https://ecom-agent-orchestrator-demo.statutorytelemetry.workers.dev

[repo-lead]: https://github.com/JPili/ai-lead-ops-agent
[demo-lead]: https://ai-lead-ops-demo.statutorytelemetry.workers.dev

[repo-triage]: https://github.com/JPili/ecom-ai-triage-agent
[demo-triage]: https://ecom-ai-triage-demo.statutorytelemetry.workers.dev

[note-suite]: https://jpili.github.io/notes/distributed-systems-suite.html
[note-suite-vl]: https://jpili.github.io/notes/distributed-systems-suite.html#veriledger
[note-suite-chaos]: https://jpili.github.io/notes/distributed-systems-suite.html#chaos-iac
[note-stream]: https://jpili.github.io/notes/python-realtime-streaming.html
[note-dns]: https://jpili.github.io/notes/edge-dns-engine.html
