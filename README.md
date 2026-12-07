# Hi, I'm Adam Blansett

**Senior Full-Stack & AI Engineer** · Cincinnati, OH area

I've spent 10+ years building and modernizing enterprise software in banking, healthcare, aviation, logistics, and market research. These days I build my own products and run AI systems on open-source models I host myself.

[Website](https://adamblansett.com) · [Free AI/GPU Tools](https://adamblansett.com/tools/) · [App Rescue](https://adamblansett.com/rescue/) · [48-Hr Audit](https://adamblansett.com/audit/) · [Blog](https://adamblansett.com/blog/) · [LinkedIn](https://linkedin.com/in/adamblansett) · [X](https://x.com/AdamBlansett) · [Email](mailto:Adam.Blansett@gmail.com)

---

## What I'm building

**Self-hosted AI systems.** I run open-source LLMs (Llama, Qwen, DeepSeek) on llama.cpp, Ollama, and Hugging Face and fine-tune them with LoRA. I'm also building a training pipeline where larger models generate and evaluate the training data used to fine-tune smaller self-hosted ones (synthetic data plus distillation). These models power my products below as well as my open-source AI platforms.

**Divinari.** A language-learning platform that brings together language study, cultural heritage, and faith-based learning. It pairs a Next.js web platform with Flutter mobile apps built with Riverpod and Clean Architecture on an offline-first data layer, with AI-assisted instruction from my self-hosted models plus Gemini.

**OmniScreener.** A crypto analysis and paper-trading research platform. It pulls Coinbase market data and technical indicators, runs ML-assisted analysis, and tracks experiments so I can check how its calls actually turned out.

## Featured agent skills, CLIs & MCP servers

Zero-install tools and drop-in guardrails for AI coding agents and production deployments:

| Project | Install / Run | What it does |
|---|---|---|
| [production-skills](https://github.com/adamblansett/production-skills) | `npx skills add adamblansett/production-skills` | Drop-in Agent Skills for Supabase RLS, Stripe webhook idempotency, zero-downtime SQL migrations, LLM sizing, and verification gates |
| [vibe-audit](https://github.com/adamblansett/vibe-audit) | `npx -y @adamblansett/vibe-audit` | Zero-dep CLI & MCP server scanning Next.js, Vite, Supabase, and Stripe repos across 20 deterministic checks in `< 2s` |
| [llm-infra-calc](https://github.com/adamblansett/llm-infra-calc) | `npx -y @adamblansett/llm-infra-calc vram` | Open pricing/GPU registry, CLI & MCP server for LLM VRAM + KV-cache sizing, API break-even, and `pgvector` HNSW RAM |
| [pg-migration-guard-mcp](https://github.com/adamblansett/pg-migration-guard-mcp) | `npx -y @adamblansett/pg-migration-guard-mcp --mcp` | Zero-dep CLI & stdio MCP server for PostgreSQL zero-downtime migration linting (`PG-001`–`PG-012`), safe SQL rewrites, `EXPLAIN` indexing, and `pgvector` HNSW sizing |
| [env-guard-mcp](https://github.com/adamblansett/env-guard-mcp) | `npx -y @adamblansett/env-guard-mcp --mcp` | Zero-dep CLI & stdio MCP server auditing `.env` files, `.gitignore` coverage, client-bundle secret leaks (`ENV-001`–`ENV-010`), and `.env.example` drift with strict secret masking |
| [ai-workforce-mcp](https://github.com/adamblansett/ai-workforce-mcp) | `npx -y @adamblansett/ai-workforce-mcp --mcp` | Zero-dep CLI & stdio MCP gateway controlling all 17 self-hosted Phase 1–3 AI Workforce APIs with SSRF guards and HTTP `409` HITL approval interception |

## Free interactive engineering tools

Client-side diagnostic and infrastructure calculators at [adamblansett.com/tools](https://adamblansett.com/tools/) (no signup or email gate):

| Tool | What it calculates |
|---|---|
| [LLM GPU & VRAM Sizing Calculator](https://adamblansett.com/tools/llm-gpu-calculator/) | Model weights + KV-cache under concurrent users, GPU tier sizing, and Ollama vs. vLLM break-even |
| [AI Token & GPU Cost Estimator](https://adamblansett.com/tools/ai-cost-calculator/) | Claude Sonnet 4.5, GPT-5, Gemini 2.5, DeepSeek V3.2, and prompt caching vs. self-hosted GPUs |
| [RAG & Vector DB Cost Calculator](https://adamblansett.com/tools/rag-cost-calculator/) | Chunk footprints, `pgvector` HNSW index RAM, and PostgreSQL vs. managed vector DB hosting |
| [App Rescue Scope & Risk Estimator](https://adamblansett.com/tools/app-rescue-estimator/) | Production risk score and targeted stabilization cost for Lovable, Cursor, Bolt, Replit & v0 MVPs |
| [Production-Readiness Grader](https://adamblansett.com/tools/production-readiness-grader/) | 8-discipline self-audit across architecture, secrets governance, database migrations, and observability |
| [Open-Source MCP Servers Hub](https://adamblansett.com/tools/mcp-servers/) | Copy-ready Claude Desktop, Cursor & Antigravity configurations for all 9 stdio MCP servers |

## Open-source AI platforms

Self-hosted, privacy-first AI systems built around local open-weight models, PII/privilege guardrails, and human-in-the-loop approvals.

### Flagship AI platforms

| Project | What it does |
|---|---|
| [ai-paralegal](https://github.com/adamblansett/ai-paralegal) | **v1.1.0** — Legal ops platform for OCR document ingestion, read-only SharePoint/S3 DMS connectors, playbook contract review with batch Track Changes `.docx` ZIP export behind attorney sign-off, citation-backed research Q&A, PII/privilege guardrails, and Bates stamping (FastAPI, pgvector, Celery, React) |
| [ai-finance-ops](https://github.com/adamblansett/ai-finance-ops) | **v1.1.0** — Self-hosted AI finance operations platform with PDF/CSV/JSON ingestion, 3-way reconciliation, QuickBooks/NetSuite ERP journal exports, 13-week cash flow & variance alerts, expense auditing, and SHA-256 SOX audit chains behind Controller gates (FastAPI, pgvector, Redis, React) |
| [ai-recruiter](https://github.com/adamblansett/ai-recruiter) | Job discovery, DNS-verified recruiter lookup, LLM fit evaluation, and Gmail outreach behind a human approval gate (FastAPI, Celery, React) |
| [ai-hr-platform](https://github.com/adamblansett/ai-hr-platform) | Standalone HR microservice for full employee lifecycle operations (integrates with `ai-recruiter`), RAG policy Q&A, leave/benefits/LMS, expense auditing, and performance reviews (FastAPI, pgvector, React) |
| [ai-customer-service](https://github.com/adamblansett/ai-customer-service) | Self-hosted AI contact center for inbound voice (Twilio/SIP/FreeSWITCH, sub-500ms barge-in) and web chat with human escalation (Next.js 16, Express) |
| [virtual-assistant](https://github.com/adamblansett/virtual-assistant) | Privacy-first autonomous executive assistant on local LLMs (Ollama/vLLM) with MCP tools and Telegram/Slack/WhatsApp approvals (Next.js) |

### Autonomous AI workforce platforms (Phase 1, Phase 2 & Phase 3)

All MIT-licensed enterprise operations platforms below share a FastAPI / SQLAlchemy 2.0 / PostgreSQL (`pgvector`) / React 18 / TypeScript stack featuring local-first Ollama inference + offline mock modes, default cloud PII redaction (`LLM_REDACT_PII_FOR_CLOUD=true`), HITL approval gates, SHA-256 hash-chained audit trails, Docker Compose, and GitHub Actions CI (`ruff`, `mypy`, `pytest`, `vitest`, `npm audit`, Trivy):

| Phase | Platform | Status & Implemented / Planned Capabilities |
|---|---|---|
| Phase 1 | [ai-sdr](https://github.com/adamblansett/ai-sdr) | **MVP** — Outbound prospecting & verified buying signals with retroactive opt-out suppression, 5-dimension ICP (`A`–`D`) + BANT/MEDDIC scoring, manager-gated sequences, CRM hygiene & HITL dedup merges, and HMAC CRM webhooks |
| Phase 1 | [ai-it-admin](https://github.com/adamblansett/ai-it-admin) | **MVP** — Joiner/mover/leaver SCIM 2.0 dry-run provisioning diffs, service telemetry & TLS/quota incident triage, SaaS access/MFA audits, and `advisory_only` hybrid vector+keyword runbooks RAG behind IT approver RBAC |
| Phase 1 | [ai-insurance-ops](https://github.com/adamblansett/ai-insurance-ops) | **MVP** — ACORD/policy clause indexing & hybrid search, FNOL claims triage & weighted SIU scoring, citation-grounded coverage verification, 3/5-year loss-run underwriting risk analysis, and PII/PHI redaction sandbox |
| Phase 1 | [ai-logistics-coordinator](https://github.com/adamblansett/ai-logistics-coordinator) | **MVP** — HMAC carrier webhook & X12 EDI 214 freight tracking, multi-constraint carrier route optimization, `409`-enforced HITL carrier comms approval gate, and ASN/BOL warehouse shrinkage reconciliation |
| Phase 2 | [ai-admin-agent](https://github.com/adamblansett/ai-admin-agent) | **MVP** — IANA timezone-aware multi-party scheduling solver, corporate travel policy & disruption contingency planner, cited pre-meeting briefing dossiers, and `P0`–`P3` SLA correspondence triage with HITL draft approvals |
| Phase 2 | [ai-qa-release-engineer](https://github.com/adamblansett/ai-qa-release-engineer) | **MVP** — OpenAPI 3.x & user-flow Playwright TypeScript + `pytest`/`httpx` E2E test synthesis, CI failure root-cause triage + GitHub Actions security audits (`WF001`–`WF008`), LLM-eval regression checks, and SSRF-guarded Go/No-Go release gates |
| Phase 2 | [ai-compliance-auditor](https://github.com/adamblansett/ai-compliance-auditor) | **MVP** — 18-control SOC 2 TSC / HIPAA / GDPR registry, deterministic config/encryption/logging/RBAC/SOP policy scanners, tamper-evident evidence bundle verification, and 30-day DSAR workflows with `409` legal-hold blocks |
| Phase 2 | [ai-procurement-manager](https://github.com/adamblansett/ai-procurement-manager) | **MVP** — 8-family MSA/DPA/Order Form playbook contract diffing, P25/median/P75 SKU/SaaS pricing benchmarks, quote-to-PO budget validation with tiered approvals, and renewal deadline renegotiation workflows |
| Phase 2 | [ai-localization-manager](https://github.com/adamblansett/ai-localization-manager) | **MVP** — Round-trip JSON/PO/Flutter ARB/Markdown catalog sync, `pgvector` semantic translation memory & DNT termbases, ICU/placeholder/HTML/RTL BiDi/formality QA, pseudo-localization, and CI missing-key release gates |
| Phase 2 | [ai-data-governance](https://github.com/adamblansett/ai-data-governance) | **MVP** — Checksum-validated PII detection (`redact`/`mask`/`hash` + HKDF/Fernet vault `tokenize`/`detokenize`), Jaro-Winkler/Soundex undoable HITL record deduplication, E.164/USPS/ISO normalizers, and PostgreSQL schema hygiene audits |
| Phase 3 | [ai-bookkeeper](https://github.com/adamblansett/ai-bookkeeper) | **v1.1.0** — OFX/QBO/Plaid bank-feed import with deduplication, receipt OCR pipeline & fuzzy matching, COA vendor-rule + local LLM categorization, `1099-NEC` (`$600`) checks, and `409`-guarded CPA workpapers |
| Phase 3 | [ai-soc-analyst](https://github.com/adamblansett/ai-soc-analyst) | **v1.1.0** — SIEM/EDR/IdP alert normalization, STIX/TAXII 2.1 feed sync, Sigma rule evaluation (`SIGMA-001`..`SIGMA-004`), IOC & MITRE ATT&CK enrichment, cited timeline reconstruction, and `409`-gated containment playbooks |
| Phase 3 | [ai-dba](https://github.com/adamblansett/ai-dba) | **MVP** — Slow-query `EXPLAIN` profiling with non-destructive `CREATE INDEX CONCURRENTLY` plans, static DDL lock-risk linting, blocking-tree & pool saturation diagnostics, WAL/bloat reliability drills, and `409`-gated HITL maintenance actions |
| Phase 3 | [ai-property-ops](https://github.com/adamblansett/ai-property-ops) | **MVP** — Emergency/urgent/routine maintenance request triage, vendor quote comparison & work-order dispatch, lease renewal tracking behind a `409` HITL notice gate, and move-in/move-out turnover inspections |
| Phase 3 | [ai-tech-writer](https://github.com/adamblansett/ai-tech-writer) | **MVP** — OpenAPI & changelog ingestion, code-vs-doc API drift detection with patch suggestions, deterministic Markdown style-guide linter, and `409`-gated HITL editorial PR publishing |
| Phase 3 | [ai-customer-success](https://github.com/adamblansett/ai-customer-success) | **MVP** — Composite customer health & churn-risk scoring, onboarding milestone playbooks, executive QBR brief synthesis, and `409`-gated HITL commercial save-play/renewal outreach |
| Phase 3 | [ai-project-manager](https://github.com/adamblansett/ai-project-manager) | **MVP** — Automated backlog hygiene linting, cross-team dependency cycle & blocker detection, P50/P85/P95 empirical sprint delivery forecasting, and `409`-gated HITL executive status digests |

## Open-source developer tools

| Project | What it does |
|---|---|
| [llm-eval-toolkit](https://github.com/adamblansett/llm-eval-toolkit) | Local contract-based evaluation CLI & stdio MCP server (`--mcp`, `v0.2.0`) that tests AI outputs against expectations, catches regressions, and compares model or prompt changes |
| [ai-app-production-auditor](https://github.com/adamblansett/ai-app-production-auditor) | Offline CLI that audits web apps (especially AI-generated ones) for config issues, exposed secrets, missing quality checks, and deployment risks |
| [frontend-backend-diagnostic](https://github.com/adamblansett/frontend-backend-diagnostic) | Diagnostic CLI that traces frontend/backend integration failures, including URL mismatches, CORS, auth, and contract drift |
| [flutter-offline-first-starter](https://github.com/adamblansett/flutter-offline-first-starter) | Starter kit for Flutter apps (Drift/SQLite, Riverpod) that keep working offline and sync when the connection returns |
| [webhook-reliability-workbench](https://github.com/adamblansett/webhook-reliability-workbench) | Local-first webhook capture CLI & stdio MCP server (`--mcp`, `v0.2.0`); verifies HMAC/Ed25519 signatures, validates fixtures, and simulates delivery failures |
| [api-contract-tester](https://github.com/adamblansett/api-contract-tester) | CLI & stdio MCP server (`--mcp`, `v0.3.0`) that validates HTTP APIs against explicit contracts, imports OpenAPI specs, and catches integration regressions |
| [release-readiness-action](https://github.com/adamblansett/release-readiness-action) | GitHub Action ([Marketplace](https://github.com/marketplace/actions/release-readiness-action)), CLI, and stdio MCP server (`--mcp`, `v1.3.0`) checking structure, docs, local secrets, SARIF, and dependencies |

## Where I've worked

- **Fifth Third Bank:** Spring Boot microservices on the authorization team, part of the authentication infrastructure that handled the bank's logins
- **GE Aviation:** Node.js APIs for aviation maintenance and fleet data, with ~95% automated test coverage
- **CareStar:** Laravel and Angular applications used to determine eligibility for government services
- **Directions Research:** Technical lead across 20+ enterprise applications; ran RabbitMQ for about 3 years across thousands of queues; built Salesforce integrations

## Tech I work with

- **Languages:** Java · TypeScript · JavaScript · PHP · Python · Dart · SQL
- **Frameworks:** Spring Boot · Node.js/Express · FastAPI · Laravel · Angular · React · Next.js · Flutter
- **AI & ML:** Llama · Qwen · DeepSeek · llama.cpp · Ollama · Hugging Face · LoRA · RAG · MCP · Gemini API
- **Infrastructure & Data:** AWS · Docker · Kubernetes · Prometheus · RabbitMQ · Redis · Celery · PostgreSQL (pgvector) · MySQL · MongoDB · SQLite/Drift
- **Security:** OAuth 2.0 · OIDC · SSO · JWT · HashiCorp Vault · AES-256-GCM

---

Need help rescuing a prototype, shipping a production build, or running private AI in your own VPC? [Book a free 30-minute call](https://adamblansett.com/book/), review [AI-Built App Rescue](https://adamblansett.com/rescue/), or start with a fixed-scope [48-Hour Codebase Audit ($2,500)](https://adamblansett.com/audit/).
