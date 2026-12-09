### Joshua Pili

Independent Full-Stack & Systems Engineer (8+ yrs), Manila (UTC+8, EU & PH citizen), daily US EST, UK GMT, and EU CET overlap.

- Portfolio & Engineering Notes: [jpili.github.io](https://jpili.github.io/)
- Resume (Web & 1-Page PDF): [jpili.github.io/resume.html](https://jpili.github.io/resume.html)
- LinkedIn: [linkedin.com/in/joshua-pili](https://www.linkedin.com/in/joshua-pili)
- Email: [joshua@statutorytelemetry.com](mailto:joshua@statutorytelemetry.com)

---

### Production Systems & Engineering Notes

Client codebases stay private under NDA; these notes document the constraints, fixes, and trade-offs.

- **Wholesale Order-to-Cash ERP** (Private, Jan 2024 - Present · PHP 8.3, MySQL, JS, Microsoft Graph): 17-module ERP (~$805K+ USD/yr, 4,200+ orders/yr, 1,350+ commits, <5 hrs/wk retainer) covering supplier-scoped SI/CR/DR serials, Date Order SOA aging with PDCs, chunked Graph sync, and keyset streaming backups. [Engineering Note](https://jpili.github.io/notes/wholesale-erp.html) | [Anonymized UI Mirror](https://jpili.github.io/demos/ledgercore-erp-anonymized.html)
- **Edge DNS & Email Auth Diagnostics** (Cloudflare Workers, 2025 - Present): Wave-batched recursive DoH worker (300s edge cache, sub-50ms on cache hits) checking RFC 7208 SPF budgets, MX/null-MX, DMARC, `_smtp._tls` (TLS-RPT), and RFC 8461 MTA-STS across 44 sender platforms, with multi-layer bot filtering and Playwright-gated CI/CD. [Engineering Note](https://jpili.github.io/notes/edge-dns-engine.html)
- **Chat Exporter for WhatsApp Web** (Local Chrome MV3, Apr - Aug 2026): Virtual-scroll DOM anchoring (`data-pre-plain-text`), locale-aware date sorting, inline-image HTML/JSON/text exports scoped strictly to `web.whatsapp.com` with `activeTab` permissions (zero external network calls; source available on request).
- **Python Streaming & Linux Media Tooling** (Private, 2025 - 2026): Python 3 multimodal WebSocket client (Pydantic, httpx, failover, Pytest across 13 modules) and zero-PyPI Linux GTK 3 / GStreamer 1.0 / PipeWire recorder verified in headless Xvfb CI.

---

### Public Code & Working Prototype

- **[JPili/idempotent-webhook-ledger](https://github.com/JPili/idempotent-webhook-ledger)** (Clean-room Python 3): Raw-body `HMAC-SHA256`, transactional `UNIQUE(event_id)` deduplication, settled/staged/dead-letter routing, integer-cent balance checks, and timeout reconciliation. [Engineering Note](https://jpili.github.io/notes/idempotent-webhooks.html)
- **[JPili/ecom-agent-orchestrator](https://github.com/JPili/ecom-agent-orchestrator)** (Working prototype on fictional sandbox data): Cloudflare Workers multi-store supervisor with single-use HMAC human write approvals, HTTP 429 retry backoff, and server-clamped custom specialist permissions. [Launch Sandbox](https://ecom-agent-orchestrator-demo.statutorytelemetry.workers.dev)

---

### Core Stack

- **Backend & Billing:** Python 3, PHP 8.3, TypeScript, Node.js, PostgreSQL, MySQL, SQLite, Stripe webhooks, Microsoft Graph API, OAuth 2.0
- **Web, Edge & QA:** JavaScript, React, Next.js, Chrome MV3, Cloudflare Workers & KV, DNS-over-HTTPS, Email Auth (SPF, DKIM, DMARC, MTA-STS), Linux (GTK 3, GStreamer, PipeWire), GitHub Actions, Playwright E2E
- **Applied AI & Integrations:** Gemini, Claude & OpenAI APIs, structured JSON tool calling, human approval flows, n8n, Make, Shopify, WooCommerce, Klaviyo, HubSpot webhooks
