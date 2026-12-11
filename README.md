### Joshua Pili

Independent Full-Stack & Systems Engineer (8+ yrs), Manila (UTC+8, EU & PH citizen), specializing in applied AI agent guardrails, idempotent payment webhooks, B2B Order-to-Cash ERPs, and edge systems with daily US EST, UK GMT, and EU CET overlap.

- Portfolio & Engineering Notes: [jpili.github.io](https://jpili.github.io/)
- Resume (Web & 1-Page PDF): [jpili.github.io/resume.html](https://jpili.github.io/resume.html)
- LinkedIn: [linkedin.com/in/joshua-pili](https://www.linkedin.com/in/joshua-pili)
- Email: [joshua@statutorytelemetry.com](mailto:joshua@statutorytelemetry.com)

---

### Public Code, Open-Source PR & Working Prototype

- **[JPili/ecom-agent-orchestrator](https://github.com/JPili/ecom-agent-orchestrator)** (Working prototype on fictional sandbox data): Cloudflare Workers multi-store supervisor with fail-closed post-LLM allowlist, single-use HMAC human write approvals, HTTP 429 retry backoff, and 24-check smoke suite. [Launch Sandbox](https://ecom-agent-orchestrator-demo.statutorytelemetry.workers.dev)
- **[JPili/idempotent-webhook-ledger](https://github.com/JPili/idempotent-webhook-ledger)** (Clean-room Python 3): Raw-body `HMAC-SHA256`, transactional `UNIQUE(event_id)` deduplication, settled/staged/dead-letter routing, integer-cent balance checks, and timeout reconciliation. [Engineering Note](https://jpili.github.io/notes/idempotent-webhooks.html)
- **[tensorpass/aiconnect PR #7](https://github.com/tensorpass/aiconnect/pull/7)** (Merged upstream PHP 8.3 / WordPress MCP contribution): HTML-to-text sanitization fix with 12 unit tests, alongside deployed Cloudflare Workers edge agents ([ai-lead-ops-agent](https://github.com/JPili/ai-lead-ops-agent), [ecom-ai-triage-agent](https://github.com/JPili/ecom-ai-triage-agent)).

---

### Production Systems & Engineering Notes

Client codebases stay private under NDA; these notes document the constraints, fixes, and trade-offs.

- **Wholesale Order-to-Cash ERP** (Private, Jan 2024 - Nov 2026 · PHP 8.3, MySQL, JS, Microsoft Graph): Built and maintained a 17-module ERP (~$805K+ USD/yr, 4,200+ orders/yr, 1,350+ commits) covering supplier-scoped SI/CR/DR serials, Date Order SOA aging with PDCs, chunked Graph sync, and keyset streaming backups. [Engineering Note](https://jpili.github.io/notes/wholesale-erp.html) | [Anonymized UI Mirror](https://jpili.github.io/demos/ledgercore-erp-anonymized.html)
- **Python Real-Time Streaming Tooling** (Private, 2025 - 2026): Python 3 real-time audio/screen streaming client on the Gemini Live API (`asyncio`, `httpx`, automatic failover, Pytest across 13 modules).
- **Edge DNS & Email Auth Diagnostics** (Cloudflare Workers, 2025 - Present): Wave-batched recursive DoH worker (300s edge cache) checking recursive SPF lookup budgets, MX, DMARC alignment, and TLS/MTA-STS diagnostics across 44 sender platforms, with host isolation, bot filtering, and Playwright-gated CI/CD. [Engineering Note](https://jpili.github.io/notes/edge-dns-engine.html)

---

### Core Stack

- **Applied AI & Guardrails:** Gemini API (Live & Flash failover), structured JSON tool calling, MCP integrations, single-use HMAC human approval flows, server-side permission guardrails, automated smoke evals
- **Backend, Data & Security:** Python 3 (`asyncio`, `httpx`, `Pytest`), PHP 8.3, WordPress, JavaScript (Node.js), MySQL/MariaDB, SQLite, Idempotent Payment Webhooks, Microsoft Graph API, RBAC / CSRF & OAuth 2.0
- **Web, Edge & Testing:** HTML5/CSS3, Cloudflare Workers & KV, DNS-over-HTTPS, Email Auth (SPF, DKIM, DMARC, MTA-STS), Linux/Bash, GitHub Actions, PHPUnit, Jest, Playwright E2E
