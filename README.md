# Joshua Pili

**Full-Stack & Systems Engineer** · Sole production owner of a 17-module B2B Order-to-Cash ERP (1,350+ commits), plus CI-verified AI guardrails, idempotent Python webhooks, real-time streaming tooling, and merged OSS.

Manila, Philippines (UTC+8 · EU/EEA & PH citizen) · Open to **Full-Time Remote, Salaried EOR & B2B** · Overlap: **APAC (UTC+8)**, **EU CET (08:00-17:00)**, **UK GMT (09:00-16:00)**, **US EST (08:00-12:00)**.

[Portfolio & Notes][portfolio] · [Resume (Web)][resume] · [1-Page PDF][resume-pdf] · [LinkedIn][linkedin] · [joshua@statutorytelemetry.com](mailto:joshua@statutorytelemetry.com)

---

## Flagship Public Repositories

Workers sandboxes run on synthetic fixtures; the Python ledger is clean-room stdlib code.

| Repository | Stack | What It Proves | Live / Note |
| :--- | :--- | :--- | :--- |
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

Client repos stay private for confidentiality; these write-ups cover real production constraints, bugs, and trade-offs.

- **B2B Order-to-Cash ERP** (`Jul 2025 - Nov 2026` · PHP 8.3, MySQL, JS, Microsoft Graph): 17-module ERP (1,350+ commits) with row-locked supplier-scoped SI/CR/DR serials, Date Order SOA aging with PDCs, chunked Graph sync, reversible JSON rollback logs, and streaming keyset backups. [Engineering Note][note-erp] · [UI Mirror][demo-erp]

- **Real-Time Python Streaming Client** (`Nov 2026 - Present` · Python 3, `asyncio`, `httpx`, Gemini Live): Dual-channel 16 kHz PipeWire PCM audio and change-gated screen client with bounded drop-oldest queues, RMS hybrid VAD, session resumption, dual-model failover, and 13 Pytest modules. [Engineering Note][note-stream]

- **Edge DNS & Email Auth Diagnostics** (`Nov 2026 - Present` · Cloudflare Workers, JS, DoH, Playwright): Wave-batched recursive DoH worker (300s cache) checking SPF budgets, MX, DMARC alignment, and MTA-STS across 44 sender platforms with host isolation and 3-tier Playwright CI (94/94 tests). [Engineering Note][note-dns]

## Core Stack

- **Applied AI & Guardrails:** Gemini API (Live & Flash failover), structured JSON tool calling, MCP integrations, single-use `HMAC-SHA256` approval flows, server-side permission guardrails, reversible audit logs & smoke evals
- **Backend, Data & Security:** Python 3 (`asyncio`, `httpx`, `Pytest`), JavaScript (Node.js), PHP 8.3, WordPress, MySQL/MariaDB, SQLite, idempotent payment webhooks, Microsoft Graph API, RBAC / CSRF & OAuth 2.0
- **Edge, Web & Testing:** Cloudflare Workers & KV, DNS-over-HTTPS, email auth (SPF, DKIM, DMARC, MTA-STS), HTML5/CSS3, Linux/Bash/SSH, GitHub Actions CI, PHPUnit, Jest, Playwright E2E

[portfolio]: https://jpili.github.io/
[resume]: https://jpili.github.io/resume.html
[resume-pdf]: https://jpili.github.io/Joshua_Pili_Resume.pdf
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
[pr-taskdesk]: https://github.com/taskdeskdev/taskdesk/pull/3158
[pr-taskdesk-orig]: https://github.com/taskdeskdev/taskdesk/pull/2530
[pr-financy]: https://github.com/open-finance-ai/financy/pull/55
[pr-crawl4ai]: https://github.com/crawl4ai-cloud/crawl4ai-sdk/pull/13

[note-erp]: https://jpili.github.io/notes/b2b-erp.html
[demo-erp]: https://jpili.github.io/demos/ledgercore-erp-anonymized.html
[note-stream]: https://jpili.github.io/notes/python-realtime-streaming.html
[note-dns]: https://jpili.github.io/notes/edge-dns-engine.html
