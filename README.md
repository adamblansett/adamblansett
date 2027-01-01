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
| [production-skills](https://github.com/adamblansett/production-skills) | `npx skills add adamblansett/production-skills` | **v2.0.0** — 10 drop-in Agent Skills for Supabase RLS, Stripe webhook idempotency, zero-downtime SQL & Laravel migrations, K8s/Helm security (`K8S-001`–`K8S-006`), Flutter offline sync, LLM sizing, and verification gates |
| [vibe-audit](https://github.com/adamblansett/vibe-audit) | `npx -y @adamblansett/vibe-audit` | Zero-dep CLI & MCP server scanning Next.js, Vite, Supabase, and Stripe repos across 20 deterministic checks in `< 2s` |
| [llm-infra-calc](https://github.com/adamblansett/llm-infra-calc) | `npx -y @adamblansett/llm-infra-calc vram` | Open pricing/GPU registry, CLI & MCP server for LLM VRAM + KV-cache sizing, API break-even, and `pgvector` HNSW RAM |
| [pg-migration-guard-mcp](https://github.com/adamblansett/pg-migration-guard-mcp) | `npx -y @adamblansett/pg-migration-guard-mcp --mcp` | Zero-dep CLI & stdio MCP server for PostgreSQL zero-downtime migration linting (`PG-001`–`PG-012`), safe SQL rewrites, `EXPLAIN` indexing, and `pgvector` HNSW sizing |
| [ai-dba-mcp](https://github.com/adamblansett/ai-dba-mcp) ([npm](https://www.npmjs.com/package/@adamblansett/ai-dba-mcp)) | `npx -y @adamblansett/ai-dba-mcp mcp` | Read-only PostgreSQL & MySQL incident triage, lock/blocking-tree analysis, `EXPLAIN (FORMAT JSON)` bottlenecks, index health (`DBA-001`–`DBA-012`), and read-only collection queries |
| [env-guard-mcp](https://github.com/adamblansett/env-guard-mcp) | `npx -y @adamblansett/env-guard-mcp --mcp` | Zero-dep CLI & stdio MCP server auditing `.env` files, `.gitignore` coverage, client-bundle secret leaks (`ENV-001`–`ENV-010`), and `.env.example` drift with strict secret masking |
| [ai-security-brain](https://github.com/adamblansett/ai-security-brain) ([npm](https://www.npmjs.com/package/@adamblansett/ai-security-brain-mcp)) | `npx -y @adamblansett/ai-security-brain-mcp` | Zero-dep stdio MCP server (15 tools, `v0.6.0`) for AegisBrain knowledge graph queries, Dijkstra & What-If simulation, K8s Admission Webhook (`K8S-001`–`K8S-006`) + OPA/Kyverno policies, scheduled collector daemon, executive JSON/CSV/PDF reports, SARIF 2.1.0 & SIEM ingest, dry-run patches (`409` HITL), and SHA-256 audit verification |
| [ai-workforce-mcp](https://github.com/adamblansett/ai-workforce-mcp) | `npx -y @adamblansett/ai-workforce-mcp --mcp` | **v1.2.0** — Zero-dep CLI & stdio MCP gateway (11 tools) controlling all 17 self-hosted Phase 1–3 AI Workforce APIs plus worker schedules, Prometheus `/metrics`, and platform orchestrator DLQ/audit/handoff tools with SSRF guards and HTTP `409` HITL interception |

## Free interactive engineering tools

Client-side diagnostic and infrastructure calculators at [adamblansett.com/tools](https://adamblansett.com/tools/) (no signup or email gate):

| Tool | What it calculates |
|---|---|
| [LLM GPU & VRAM Sizing Calculator](https://adamblansett.com/tools/llm-gpu-calculator/) | Model weights + KV-cache under concurrent users, GPU tier sizing, and Ollama vs. vLLM break-even |
| [AI Token & GPU Cost Estimator](https://adamblansett.com/tools/ai-cost-calculator/) | Claude Sonnet 4.5, GPT-5, Gemini 2.5, DeepSeek V3.2, and prompt caching vs. self-hosted GPUs |
| [RAG & Vector DB Cost Calculator](https://adamblansett.com/tools/rag-cost-calculator/) | Chunk footprints, `pgvector` HNSW index RAM, and PostgreSQL vs. managed vector DB hosting |
| [App Rescue Scope & Risk Estimator](https://adamblansett.com/tools/app-rescue-estimator/) | Production risk score and targeted stabilization cost for Lovable, Cursor, Bolt, Replit & v0 MVPs |
| [Production-Readiness Grader](https://adamblansett.com/tools/production-readiness-grader/) | 8-discipline self-audit across architecture, secrets governance, database migrations, and observability |
| [AI Security Brain & Attack-Path Simulator](https://adamblansett.com/tools/security-brain-simulator/) | Toggle IAM, MFA, public bucket, and repo secret findings to simulate live attack paths, choke points, compliance impacts, and dry-run Terraform/SCIM/PR patches |
| [Open-Source MCP Servers Hub](https://adamblansett.com/tools/mcp-servers/) | Copy-ready Claude Desktop, Cursor & Antigravity configurations for all 12 stdio MCP servers (including `ai-app-production-auditor v0.3.0 --mcp`) |

## Open-source AI platforms

Self-hosted, privacy-first AI systems built around local open-weight models, PII/privilege guardrails, and human-in-the-loop approvals.

### Flagship AI platforms

| Project | What it does |
|---|---|
| [ai-security-brain](https://github.com/adamblansett/ai-security-brain) | **v0.6.0 (AegisBrain)** — Dual-mode AI IT Security Brain uniting Kubernetes Admission Webhook (`K8S-001`–`K8S-006`) + OPA/Kyverno policies, scheduled collector daemon, executive JSON/CSV/PDF reports, Splunk/Elastic/Sentinel SIEM ingest, live GitHub/AWS/Okta/GCP/Azure posture collectors, SARIF 2.1.0 I/O, opt-in OIDC/SAML 2.0 SSO, and SOC 2/HIPAA/GDPR/NIST compliance in a PostgreSQL 16 + `pgvector` HNSW knowledge graph (CI-proven `FORCE RLS`) with live-SSE SVG attack-path & What-If control plane, GHCR Docker images, PBKDF2/HMAC vaulted credentials, Helm chart, QLoRA verifier/eval, dry-run Terraform/SCIM/PR patching (`409` HITL + SoD), and 15-tool stdio MCP server |
| [ai-paralegal](https://github.com/adamblansett/ai-paralegal) | **v1.2.0** — Legal ops platform with `ai-workforce-core` integration, signed HMAC handoffs behind `409` General Counsel HITL gates, GHCR SBOM/provenance images, OCR document ingestion, read-only SharePoint/S3 DMS connectors, playbook contract review with batch Track Changes `.docx` ZIP export, citation-backed research Q&A, PII/privilege guardrails, and Bates stamping (FastAPI, pgvector, Celery, React) |
| [ai-finance-ops](https://github.com/adamblansett/ai-finance-ops) | **v1.2.0** — Self-hosted AI finance operations platform with `ai-workforce-core` integration, signed HMAC PO handoffs (`>= $10k` `409` HITL/SoD gate), GHCR SBOM/provenance images, PDF/CSV/JSON ingestion, 3-way reconciliation, QuickBooks/NetSuite ERP journal exports, 13-week cash flow & variance alerts, expense auditing, and SHA-256 SOX audit chains (FastAPI, pgvector, Redis, React) |
| [ai-recruiter](https://github.com/adamblansett/ai-recruiter) | Job discovery, DNS-verified recruiter lookup, LLM fit evaluation, and Gmail outreach behind a human approval gate, with GHCR SPDX SBOM & signed build provenance (FastAPI, Celery, React) |
| [ai-hr-platform](https://github.com/adamblansett/ai-hr-platform) | Standalone HR microservice for full employee lifecycle operations (integrates with `ai-recruiter`), RAG policy Q&A, leave/benefits/LMS, expense auditing, and performance reviews, with GHCR SPDX SBOM & signed build provenance (FastAPI, pgvector, React) |
| [ai-customer-service](https://github.com/adamblansett/ai-customer-service) | **v1.1.0** — Self-hosted AI contact center for inbound voice (Twilio/SIP/FreeSWITCH, sub-500ms barge-in) and web chat with human escalation, interactive WebRTC voice sandbox, and GHCR SBOM/provenance images (Next.js 16, Express) |
| [virtual-assistant](https://github.com/adamblansett/virtual-assistant) | **v1.1.0** — Privacy-first autonomous executive assistant on local LLMs (Ollama/vLLM) with MCP tools, Telegram/Slack/WhatsApp approvals, automated benchmark matrix publishing, and GHCR SBOM/provenance images (Next.js) |

### Autonomous AI workforce platforms (Phase 1, Phase 2 & Phase 3)

All MIT-licensed enterprise operations platforms below share a FastAPI / SQLAlchemy 2.0 / PostgreSQL (`pgvector`) / React 18 / TypeScript stack featuring local-first Ollama inference + offline mock modes, default cloud PII redaction (`LLM_REDACT_PII_FOR_CLOUD=true`), HITL approval gates, SHA-256 hash-chained audit trails, Celery Beat scheduled sweeps, Prometheus `/metrics`, Playwright Chromium E2E, Docker Compose, GHCR images with SPDX SBOM & signed build provenance across all 19 suite platforms, and GitHub Actions CI (`ruff`, `mypy`, `pytest`, `vitest`, `playwright`, `npm audit`, Trivy):

| Phase | Platform | Status & Implemented Capabilities |
|---|---|---|
| Phase 1 | [ai-sdr](https://github.com/adamblansett/ai-sdr) | **v1.1.0** — Outbound prospecting & verified buying signals with retroactive opt-out suppression, 5-dimension ICP (`A`–`D`) + BANT/MEDDIC scoring, manager-gated sequences, Celery Beat hygiene sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 1 | [ai-it-admin](https://github.com/adamblansett/ai-it-admin) | **Phase 2** — Joiner/mover/leaver SCIM 2.0 dry-run diffs, live Okta & Microsoft Entra ID SCIM 2.0 connectors behind `409` HITL deprovisioning, Celery Beat scheduled access/MFA/license audits, telemetry triage, Playwright E2E, and `advisory_only` runbooks RAG |
| Phase 1 | [ai-insurance-ops](https://github.com/adamblansett/ai-insurance-ops) | **v1.1.0** — ACORD/policy clause indexing & hybrid search, FNOL claims triage & weighted SIU scoring, citation-grounded coverage verification, Celery Beat SIU/renewal sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 1 | [ai-logistics-coordinator](https://github.com/adamblansett/ai-logistics-coordinator) | **v1.1.0** — HMAC carrier webhook & X12 EDI 214 freight tracking, multi-constraint carrier route optimization, `409`-enforced HITL carrier comms approval gate, Celery Beat SLA sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 2 | [ai-admin-agent](https://github.com/adamblansett/ai-admin-agent) | **v1.1.0** — IANA timezone-aware multi-party scheduling solver, corporate travel policy & disruption planner, cited briefing dossiers, `P0`–`P3` SLA correspondence triage with HITL approvals, Celery Beat sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 2 | [ai-qa-release-engineer](https://github.com/adamblansett/ai-qa-release-engineer) | **v1.1.0** — OpenAPI 3.x & Playwright/pytest E2E synthesis, CI failure triage & workflow security audits (`WF001`–`WF008`), signed Phase 3 HMAC release-incident handoffs to `ai-it-admin`, Prometheus `/metrics`, and Playwright E2E |
| Phase 2 | [ai-compliance-auditor](https://github.com/adamblansett/ai-compliance-auditor) | **v1.1.0** — 18-control SOC 2 TSC / HIPAA / GDPR registry, deterministic policy scanners, tamper-evident evidence bundles, signed Phase 3 HMAC DSAR handoffs to `ai-data-governance` with `409` legal-hold blocks, Prometheus `/metrics`, and Playwright E2E |
| Phase 2 | [ai-procurement-manager](https://github.com/adamblansett/ai-procurement-manager) | **v1.1.0** — 8-family MSA/DPA contract diffing, P25/median/P75 SKU benchmarks, quote-to-PO validation, signed Phase 3 HMAC PO handoffs to `ai-finance-ops` (`>= $10k` `409` HITL), Celery Beat renewal sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 2 | [ai-localization-manager](https://github.com/adamblansett/ai-localization-manager) | **v1.1.0** — Round-trip JSON/PO/Flutter ARB/Markdown catalog sync, `pgvector` semantic TM & DNT termbases, ICU/RTL BiDi QA, SHA-256 audit hash-chaining, Celery Beat QA sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 2 | [ai-data-governance](https://github.com/adamblansett/ai-data-governance) | **v1.1.0** — Checksum-validated PII redaction & HKDF/Fernet tokenization, HITL deduplication, signed Phase 3 HMAC DSAR handoff receiver (`409` DPO erasure gate), Celery Beat PII/schema sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 3 | [ai-bookkeeper](https://github.com/adamblansett/ai-bookkeeper) | **v1.2.0** — OFX/QBO/Plaid bank-feed import, receipt OCR & fuzzy matching, COA categorization, `1099-NEC` (`$600`) checks, `409`-guarded CPA workpapers, Celery Beat reconciliation/1099 sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 3 | [ai-soc-analyst](https://github.com/adamblansett/ai-soc-analyst) | **v1.2.0** — SIEM/EDR/IdP alert normalization, STIX/TAXII 2.1 sync, Sigma evaluation (`SIGMA-001`..`SIGMA-004`), IOC & MITRE ATT&CK enrichment, `409`-gated containment playbooks, Celery Beat sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 3 | [ai-dba](https://github.com/adamblansett/ai-dba) | **v1.2.0** — Slow-query `EXPLAIN` profiling with `CREATE INDEX CONCURRENTLY` plans, static DDL lock-risk linting, blocking-tree & WAL/bloat drills, `409`-gated maintenance actions, Celery Beat sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 3 | [ai-property-ops](https://github.com/adamblansett/ai-property-ops) | **v1.2.0** — Emergency/urgent/routine maintenance triage, vendor quote comparison & dispatch, lease renewal tracking behind a `409` HITL notice gate, Celery Beat SLA/renewal sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 3 | [ai-tech-writer](https://github.com/adamblansett/ai-tech-writer) | **v1.2.0** — OpenAPI & changelog ingestion, code-vs-doc API drift detection, deterministic Markdown style linter, `409`-gated editorial PR publishing, Celery Beat drift/style sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 3 | [ai-customer-success](https://github.com/adamblansett/ai-customer-success) | **v1.2.0** — Composite customer health & churn-risk scoring, onboarding playbooks, QBR brief synthesis, `409`-gated save-play/renewal outreach, Celery Beat health/renewal sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 3 | [ai-project-manager](https://github.com/adamblansett/ai-project-manager) | **v1.2.0** — Backlog hygiene linting, cross-team dependency cycle detection, P50/P85/P95 empirical sprint delivery forecasting, `409`-gated status digests, Celery Beat forecast/cycle sweeps, Prometheus `/metrics`, and Playwright E2E |
| Phase 3 | [ai-workforce-core](https://github.com/adamblansett/ai-workforce-core) | **v0.2.0** — Shared Python 3.11+ core library unifying `LLMRouter` (local-first + circuit breakers), Luhn-checked `PIIRedactor`, SHA-256 `AuditChain`, HTTP `409` `HITLGate` + SoD, DNS-rebinding `SSRFGuard`, `v1=` HMAC-SHA256 handoffs, Prometheus + W3C `traceparent` telemetry, and RBAC + sliding-window rate-limit middleware |
| Phase 3 | [ai-workforce-platform](https://github.com/adamblansett/ai-workforce-platform) | **v0.3.0** — Signed HMAC-SHA256 inter-agent event handoffs, multi-service HTTP E2E harness, DLQ replay & HITL approval APIs, policy/tracing middleware, ArgoCD `ApplicationSet`, hardened Kubernetes/Helm umbrella chart (`0.3.0`), GHCR SBOM/provenance images, Grafana/Prometheus/OTel observability, and 3-minute prospect walkthrough demos |

## Open-source developer tools

| Project | What it does |
|---|---|
| [llm-eval-toolkit](https://github.com/adamblansett/llm-eval-toolkit) | Local contract-based evaluation CLI & stdio MCP server (`--mcp`, `v0.2.0`) with npm OIDC Trusted Publishing & provenance workflow that tests AI outputs against expectations, catches regressions, and compares model or prompt changes |
| [ai-app-production-auditor](https://github.com/adamblansett/ai-app-production-auditor) | Offline CLI & 4-tool stdio MCP server (`--mcp`, `v0.3.0`, `server.json`, `smithery.yaml`) auditing web apps (especially AI-generated ones) across core production rules plus all 6 integrated `frontend-backend-diagnostic` rule packs (`--packs`) |
| [frontend-backend-diagnostic](https://github.com/adamblansett/frontend-backend-diagnostic) | Diagnostic CLI & reusable rule-pack catalog (`v1.2.0`) that traces frontend/backend integration failures, including URL mismatches, CORS, auth, and contract drift |
| [flutter-offline-first-starter](https://github.com/adamblansett/flutter-offline-first-starter) | Starter kit (`v1.3.0`) for Flutter mobile & WASM web apps (Drift/SQLite with conditional native/web exports, Riverpod) with ConflictResolutionPage diff UI and Firebase Firestore / Supabase PostgREST sync adapters |
| [webhook-reliability-workbench](https://github.com/adamblansett/webhook-reliability-workbench) | Local-first webhook capture CLI & stdio MCP server (`--mcp`, `v0.2.0`) with npm OIDC Trusted Publishing & provenance workflow; verifies HMAC/Ed25519 signatures, validates fixtures, and simulates delivery failures |
| [api-contract-tester](https://github.com/adamblansett/api-contract-tester) | CLI & stdio MCP server (`--mcp`, `v0.3.0`) with npm OIDC Trusted Publishing & provenance workflow that validates HTTP APIs against explicit contracts, imports OpenAPI specs, and catches integration regressions |
| [release-readiness-action](https://github.com/adamblansett/release-readiness-action) | GitHub Action ([Marketplace](https://github.com/marketplace/actions/release-readiness-action)), CLI, and stdio MCP server (`--mcp`, `v1.3.0`) checking structure, docs, local secrets, SARIF, and dependencies |
| [queue-dlq-inspector](https://github.com/adamblansett/queue-dlq-inspector) ([npm](https://www.npmjs.com/package/@adamblansett/queue-dlq-inspector)) | **v0.2.0** — Multi-broker DLQ inspector (AWS SQS, RabbitMQ, Redis Streams, Apache Kafka DLT) with poison clustering, CSV export, safe replay planning, and retry-storm simulator |
| [auth-session-hardener-check](https://github.com/adamblansett/auth-session-hardener-check) ([npm](https://www.npmjs.com/package/@adamblansett/auth-session-hardener-check)) | **v0.2.0** — Static auth/session config & `.env` auditor (`AUTH-001`–`AUTH-012`, SARIF 2.1.0) covering JWT, cookies, CORS, OAuth/OIDC PKCE, rate limiting, and JTI replay protection |
| [local-llm-router-bench](https://github.com/adamblansett/local-llm-router-bench) ([npm](https://www.npmjs.com/package/@adamblansett/local-llm-router-bench)) | **v0.2.0** — Local (Ollama) vs. hosted LLM routing policies, p50/p95/p99 latency, structured JSON adherence, GPU break-even volume calculator, and CSV benchmarking |
| [drift-sync-conflict-bench](https://github.com/adamblansett/drift-sync-conflict-bench) ([npm](https://www.npmjs.com/package/@adamblansett/drift-sync-conflict-bench)) | **v0.2.0** — Seeded deterministic chaos simulator & Monte Carlo sweep benchmarking LWW, HLC, field-level merge, and vector-clock conflict detection |

## Multi-framework TypeScript packages (Core + Thin Adapters)

Zero-runtime-dependency strict TypeScript libraries (`v0.2.0`, automated Node 24 npm OIDC Trusted Publishing & SLSA provenance) live on [npm](https://www.npmjs.com/~adamblansett) exposing framework-agnostic cores plus optional subpath adapters for React, Next.js App Router, Vue 3, and Angular:

| Package | Adapters / CLI | What it does |
|---|---|---|
| [typed-contract-fetch](https://github.com/adamblansett/typed-contract-fetch) ([npm](https://www.npmjs.com/package/@adamblansett/typed-contract-fetch)) | `.`, `./react`, `./next`, `./vue`, `./angular` | Runtime API contract validation (Standard Schema v1 + `c`), schema drift telemetry (`warn-drift` / `strict`), exponential backoff + jitter, and typed error boundaries |
| [offline-sync-web](https://github.com/adamblansett/offline-sync-web) ([npm](https://www.npmjs.com/package/@adamblansett/offline-sync-web)) | `.`, `./react`, `./next`, `./vue`, `./angular` | Browser offline-first outbox (`IndexedDB`/Memory), mutation coalescing, DLQ retry/discard, cross-tab locks, and deterministic conflict resolution |
| [next-rsc-boundary-guard](https://github.com/adamblansett/next-rsc-boundary-guard) ([npm](https://www.npmjs.com/package/@adamblansett/next-rsc-boundary-guard)) | `.`, `./server-actions`, `next-rsc-guard` CLI | Static Next.js App Router scanner (`RSC-001`–`RSC-008`, SARIF 2.1.0, inline suppressions) + runtime serialization & guarded Server Action wrapper |
| [ai-stream-guard](https://github.com/adamblansett/ai-stream-guard) ([npm](https://www.npmjs.com/package/@adamblansett/ai-stream-guard)) | `.`, `./react`, `./next`, `./vue`, `./angular` | Prompt PII/secret & custom egress redaction, OpenAI/Anthropic SSE delta extractors, incremental JSON parsing, `maxOutputTokens` circuit breaker, and TTFT/cost telemetry |
| [auth-session-shield](https://github.com/adamblansett/auth-session-shield) ([npm](https://www.npmjs.com/package/@adamblansett/auth-session-shield)) | `.`, `./react`, `./vue`, `./angular` | Frontend session state machine, safe JWT claim/expiry parser, single-flight cross-tab refresh & activity heartbeat, logout reasons, and client auth surface audit |

## Laravel Composer packages (Packagist)

Focused, Orchestra Testbench-verified Laravel 11 & 12 packages (`v0.2.0` releases, automated PHP 8.2–8.4 release verification & Packagist tag sync) live on [Packagist](https://packagist.org/packages/adamblansett/):

| Package | Install | What it does |
|---|---|---|
| [laravel-queue-dlq-guard](https://github.com/adamblansett/laravel-queue-dlq-guard) ([Packagist](https://packagist.org/packages/adamblansett/laravel-queue-dlq-guard)) | `composer require adamblansett/laravel-queue-dlq-guard` | Poison-job classification, safe rate-throttled replay (`--dry-run`, `--rate`), `queue:dlq:quarantine`, Prometheus metrics, and `/health` evaluator |
| [laravel-ai-egress-guard](https://github.com/adamblansett/laravel-ai-egress-guard) ([Packagist](https://packagist.org/packages/adamblansett/laravel-ai-egress-guard)) | `composer require adamblansett/laravel-ai-egress-guard` | Outbound LLM HTTP middleware & `AiEgress` facade redacting/blocking secrets & PII while enforcing per-tenant token/USD budget caps |
| [laravel-auth-surface-check](https://github.com/adamblansett/laravel-auth-surface-check) ([Packagist](https://packagist.org/packages/adamblansett/laravel-auth-surface-check)) | `composer require adamblansett/laravel-auth-surface-check` | Artisan + CI security scanner (`LAUTH-001`–`LAUTH-008`, SARIF 2.1.0, `--baseline`) for Sanctum TTLs, Blade `{!! !!}` sinks, mass assignment, CORS, and cookies |
| [laravel-migration-lock-check](https://github.com/adamblansett/laravel-migration-lock-check) ([Packagist](https://packagist.org/packages/adamblansett/laravel-migration-lock-check)) | `composer require adamblansett/laravel-migration-lock-check` | Artisan + CI migration safety linter (`LMIG-001`–`LMIG-008`, SARIF 2.1.0, `--after=`) catching table rewrites, missing `lock_timeout`, unindexed FKs, and backfills |
| [laravel-idempotent-webhooks](https://github.com/adamblansett/laravel-idempotent-webhooks) ([Packagist](https://packagist.org/packages/adamblansett/laravel-idempotent-webhooks)) | `composer require adamblansett/laravel-idempotent-webhooks` | Constant-time Stripe, GitHub, RevenueCat & HMAC signature verification, replay-window protection, atomic DB/Cache deduplication, and `webhooks:prune` |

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

---

## Legal & Open-Source Disclaimer

All open-source software, AI platforms, MCP servers, diagnostic tools, and documentation linked from this profile are provided **"as is"**, without warranty of any kind, under each repository's respective open-source license. Nothing in these repositories or their outputs constitutes financial, investment, accounting, tax, legal, insurance, employment, security, or other professional advice. **AI models and automated tools can make mistakes**—outputs may be inaccurate, incomplete, outdated, or hallucinated and must be independently verified by a qualified professional before acting, filing, deploying, or relying on them. **Use at your own risk:** neither the author nor any contributors shall be held liable for any direct, indirect, incidental, consequential, financial, or other damages, losses, penalties, or decisions arising from the use of or reliance on any software or outputs linked from this profile.
