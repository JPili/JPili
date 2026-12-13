# Joshua Pili

**Full-Stack & Systems Engineer (8+ yrs)** · Applied AI Guardrails, Idempotent Webhooks, B2B ERPs & Edge Systems

Manila, Philippines (UTC+8 · EU & PH citizen) · Open to **full-time remote / salaried EOR roles** and **remote B2B engagements** · Daily live overlap with **APAC (UTC+8)**, **US EST (08:00-12:00)**, **UK GMT (09:00-16:00)**, and **EU CET (08:00-17:00)**.

[Portfolio & Notes][portfolio] · [Resume (Web & PDF)][resume] · [LinkedIn][linkedin] · [joshua@statutorytelemetry.com](mailto:joshua@statutorytelemetry.com)

---

## Flagship Public Repositories

Deployed Cloudflare Workers sandboxes run on synthetic fixtures with deterministic tests; the Python ledger is clean-room stdlib code.

| Repository | Stack | What It Proves | Live / Note |
| :--- | :--- | :--- | :--- |
| **[ecom-agent-orchestrator][repo-orch]**<br>[![CI][badge-orch]][ci-orch] | Workers, JS, Gemini Flash | Post-LLM allowlist, single-use `HMAC-SHA256` write approvals, HTTP 429 retry backoff, 24/24 smoke checks | [Sandbox][demo-orch] |
| **[idempotent-webhook-ledger][repo-wh]**<br>[![Python CI][badge-wh]][ci-wh] | Python 3, SQLite, `unittest` | Raw-body `HMAC-SHA256` + replay window, `UNIQUE(event_id)` dedup, integer-cent ledger, timeout recovery, 15/15 CI tests | [Note][note-wh] |
| **[ai-lead-ops-agent][repo-lead]**<br>[![CI][badge-lead]][ci-lead] | Workers, JS, Gemini API | Pre-LLM TCPA opt-out & prompt-injection gate, automatic model failover, verified-vs-inferred facts, 9/9 tests | [Demo][demo-lead] |
| **[ecom-ai-triage-agent][repo-triage]**<br>[![CI][badge-triage]][ci-triage] | Workers, JS, Gemini API | Anti-leakage order grounding, pre/post-LLM policy guards, structured webhook JSON, 11/11 test groups | [Demo][demo-triage] |

## Open-Source Contributions

- **Merged:** [tensorpass/aiconnect#7][pr-aiconnect] - PHP 8.3 / WordPress MCP HTML-to-text block-tag spacing fix, verified with 12 PHP unit tests.
- **Open (under review):**
  - [taskdeskdev/taskdesk#2530][pr-taskdesk] - Node.js Gmail RFC 2047 address-header parsing and outgoing MIME encoding for commas in encoded sender names (`kit/lib/inboxsync.mjs`).
  - [open-finance-ai/financy#55][pr-financy] - Optional `idempotencyKey` support and header validation on local MCP draft tools.
  - [crawl4ai-cloud/crawl4ai-sdk#13][pr-crawl4ai] - Optional `Idempotency-Key` header on `POST /tools/batch`.

## Production Systems & Engineering Notes

Client codebases stay private under NDA; these write-ups document real production constraints, bugs, and trade-offs.

- **Wholesale Order-to-Cash ERP** (`Jan 2024 - Nov 2026` · PHP 8.3, MySQL, JS, Microsoft Graph): 17-module ERP (~$805K+ USD/yr, 4,200+ orders/yr, 1,350+ commits) with supplier-scoped SI/CR/DR serials, Date Order SOA aging with PDCs, chunked Graph sync, and keyset streaming backups. [Engineering Note][note-erp] · [Anonymized UI Mirror][demo-erp]

- **Real-Time Python Streaming Client** (`2025 - Present` · Python 3, `asyncio`, `httpx`, Gemini Live API): Dual-channel 16 kHz PipeWire PCM audio and change-gated screen client with bounded drop-oldest queues, RMS hybrid VAD, session resumption, dual-model failover, and 13 Pytest modules. [Engineering Note][note-stream]

- **Edge DNS & Email Auth Diagnostics** (`2025 - Present` · Cloudflare Workers, JS, DoH, Playwright): Wave-batched recursive DoH worker (300s edge cache) checking SPF lookup budgets, MX, DMARC alignment, and MTA-STS across 44 sender platforms with host isolation and Playwright-gated CI/CD. [Engineering Note][note-dns]

## Core Stack

- **Applied AI & Guardrails:** Gemini API (Live & Flash failover), structured JSON tool calling, MCP integrations, single-use HMAC human approval flows, server-side permission guardrails, automated smoke evals
- **Backend, Data & Security:** Python 3 (`asyncio`, `httpx`, `Pytest`), PHP 8.3, WordPress, JavaScript (Node.js), MySQL/MariaDB, SQLite, Idempotent Payment Webhooks, Microsoft Graph API, RBAC / CSRF & OAuth 2.0
- **Web, Edge & Testing:** HTML5/CSS3, Cloudflare Workers & KV, DNS-over-HTTPS, Email Auth (SPF, DKIM, DMARC, MTA-STS), Linux/Bash, GitHub Actions, PHPUnit, Jest, Playwright E2E

[portfolio]: https://jpili.github.io/
[resume]: https://jpili.github.io/resume.html
[linkedin]: https://www.linkedin.com/in/joshua-pili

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
[pr-taskdesk]: https://github.com/taskdeskdev/taskdesk/pull/2530
[pr-financy]: https://github.com/open-finance-ai/financy/pull/55
[pr-crawl4ai]: https://github.com/crawl4ai-cloud/crawl4ai-sdk/pull/13

[note-erp]: https://jpili.github.io/notes/wholesale-erp.html
[demo-erp]: https://jpili.github.io/demos/ledgercore-erp-anonymized.html
[note-stream]: https://jpili.github.io/notes/python-realtime-streaming.html
[note-dns]: https://jpili.github.io/notes/edge-dns-engine.html
