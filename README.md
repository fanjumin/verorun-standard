# VeroRun — Enterprise AI Operating System for Agentic Workloads

[![Version](https://img.shields.io/badge/version-0.72.4-blue.svg)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-EULA%20v1.0-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)]()
[![Plugins](https://img.shields.io/badge/plugins-56-orange.svg)](plugins/)

**VeroRun is an enterprise AI operating system deployed on customer-owned servers: the kernel defines how it runs, plugins declare what runs — making intelligent execution trustworthy, verifiable, and traceable.**

The engine core is a persistent multi-agent runtime built on five execution primitives — **Multi-Agent collaboration** (role matrix + task decomposition + parallel dispatch + self-evaluating retry + Reflexion memory evolution), **knowledge retrieval** (RAG hybrid search: pgvector vectors + pg_trgm keywords + RRF fusion + hierarchical memory), **process orchestration** (DAG workflow engine + event-bus triggers + Cron scheduling), **model access** (UnifiedLLM gateway, provider-agnostic, transparent routing + automatic failover), and **platform integrity** (VeroGuard runtime integrity verification + offline licensing). The Master Agent (Athena) decomposes instructions into subtasks, dispatches them to specialized Agents for parallel execution, and aggregates the results — producing PPTX/DOCX/Markdown documents, images, structured data, knowledge-base embeddings, or alert notifications. All business capabilities are declared and assembled as plugins — a plugin is an application, a plugin is an industry.

> **Data ownership**: VeroRun runs entirely on customer-owned infrastructure. Customer business data never leaves the deployment and is never used for model training. VeroGuard exists to protect the licensing and integrity of the VeroRun platform itself — it does not hold, manage, or claim any rights over customer assets.

---

## Key Features

- **Orchestrable Multi-Role Agent Matrix**: Athena (master) + 14 typed sub-roles = 15 core roles (31 role YAML definitions including edition-specific research / finance overrides), role division + task-decomposition orchestration, auto-registration of extended agents.
- **Four-Stage Discussion Protocol (Agent Discussion v2.0)**: Planner → Reviewer → Revise → Decider, separating generation from review and gatekeeping plans before execution.
- **Dynamic Prompt System**: database-driven `PromptResolver`, four-layer assembly + scenario differentiation + multi-version management.
- **Cognitive Evolution Engine (CogEvolution)**: RAG vector retrieval, layered memory, Reflexion learning, Prompt Evolution, forming a "memory → reflection → optimization → behavioral evolution" loop.
- **Visual Workflow Engine**: DAG node orchestration, Cron scheduling, tiered worker pools — a general execution carrier for any process.
- **Multi-Provider LLM Gateway (UnifiedLLM)**: provider-agnostic unified API, 15 landed providers — 9 self-hosted vendors (DeepSeek / OpenAI / Ollama / Gemini / Grok / KIMI / Zhipu GLM / Anthropic / Edge-TTS) + 6 aggregators (Alibaba Bailian DashScope / Tencent TokenHub / Baidu Qianfan / OpenRouter / SiliconFlow / Volcengine Ark) + 120 model seed records (main seed 96 + OpenRouter free-tier 24), transparent model substitution, automatic failover, key management, budget gate, 4-level quota — **zero kernel hardcoded provider/model**.
- **Deliverables Hub**: one research report, three synchronized export formats (XLSX / PPTX / Markdown) from a single pipeline — regenerate with adjusted assumptions, edit table figures, and all formats re-render in sync.
- **Zero-Literal Plugin Configuration**: plugin-level provider/model are no longer hardcoded — `enterprise_verify` OCR + audit settings and the fallback literals in `mini_app_builder` and `analytics` now read `system_config` keys (`ai_text_provider` / `ai_text_model` / `enterprise_verify_ocr_*` / `enterprise_verify_audit_*`).
- **Plugin Ecosystem**: 56 built-in plugins carry any business form, full lifecycle management, plugin marketplace, licensing engine.

Kernel design principle: **business semantics are declared entirely by plugins** — adding a business capability is equivalent to assembling a plugin, keeping the kernel stable.

---

## Architecture

### Engine Base vs. Application Layer

> **The engine base defines "how it runs"; application plugins define "what runs".**

```text
┌──────────────────────────────────────────────────────────────┐
│ Application Layer  Plugin apps: knowledge · content · commerce│
│                   · communications · ops …                    │
│                   56 built-in plugins; any business via plugins│
├──────────────────────────────────────────────────────────────┤
│ Engine Base       Multi-role AI Agent Matrix + Discussion     │
│                   Knowledge memory (vector) · Workflow · PromptResolver │
├──────────────────────────────────────────────────────────────┤
│ Runtime Layer     UnifiedLLM gateway · Plugin manager · Themes │
├──────────────────────────────────────────────────────────────┤
│ Guard Layer       VeroGuard unified daemon (health/integrity/ │
│                   heartbeat)                                  │
└──────────────────────────────────────────────────────────────┘
```

### Service Topology

| Port | Domain | systemd Unit | App | Responsibility |
|---|---|---|---|---|
| 8081 | main domain | `verorun-main` | `auth_server` | Main site, login, captcha proxy |
| 8083 | `platform.*` | `verorun-auth` | `main_site` (Platform Console) | User console, subscription |
| 8084 | `admin.*` | `verorun-admin` | `admin/app.py` | Admin panel, Agent matrix, automation, CMS |
| 8085 | — | `verorun-health` | `health_service.app` | Internal health check endpoint |
| — | — | `verorun-guardian` | `veroguard.guardian` | Unified daemon (health + integrity + heartbeat) |

> Note: `auth-center/` is a **shared code library** (models / services / routes) imported by each service; port 8083 actually runs the `main_site` app.

### Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11+, Flask, Gunicorn |
| Database | PostgreSQL (production, with pgvector) / SQLite (dev fallback) |
| Cache | Redis |
| Reverse proxy | Nginx + Let's Encrypt |
| Workflow editor | React 18.3.1 + React Flow |
| Visualization | Chart.js, ECharts, Quill.js |
| Daemon build | Nuitka (standalone binary) |
| Image generation | FLUX.1-pro (SiliconFlow), Tongyi Wanxiang |

---

## Quick Start

### Deployment Types

| `INSTALL_TYPE` | Scenario | Repository | Domain/HTTPS |
|---|---|---|---|
| `website` | Production site (domain + HTTPS) | `verorun-code` | Yes |
| `professional` | Enterprise intranet (LAN access) | `verorun-code` | No |
| `development` | Development (full source, requires SSH key) | `verorun-code` | No |
| `omni` | Omni edition (desktop + service unified deployment) | `verorun-standard` | No |

### One-command Deployment (Ubuntu 22.04 / 24.04)

```bash
# Production site (with domain)
git clone git@github.com:fanjumin/verorun-code.git && cd verorun-code
sudo env INSTALL_TYPE=website bash deploy/install.sh install your-domain.com

# Enterprise intranet (IP-based access)
sudo env INSTALL_TYPE=professional bash deploy/install.sh install
```

Region selection: `--region=cn` (Mainland China, defaults to `api.verorun.cn`) / `--region=global` (international, defaults to `api.verorun.com`).

The install mode runs automatically: system deps → PostgreSQL → user/dirs → clone → venv → `.env` → systemd services → Nginx → start → **DB migration + seed (automatic)**. SSL requires manually running certbot after DNS resolves.

### Docker

```bash
# PG_PASSWORD and MINI_APP_PG_PASSWORD must be set in .env first
docker compose up -d          # exposes port 80, single container (supervisord orchestrates all services)
```

### Local Development

```bash
pip install -r requirements.txt
cp .env .env.local            # create local config from existing .env
flask run --port 8081
```

---

## Engine Base

### AI Engine — Multi-Role Agent Matrix (Athena + 14 Typed Sub-Roles = 15 Core Roles)

VeroRun hands complex tasks to a group of specialized, reviewable Agent roles: the master decomposes tasks, sub-roles each do their part, the reviewer challenges the plan, and the decider signs off on the conclusion.

| Role | Slug | Type | Model | Responsibility |
|---|---|---|---|---|
| Athena | `athena` | master | openai/gpt-4o | Task decomposition, orchestration, reporting, escalation, system management |
| Content | `content` | sub | siliconflow/DeepSeek-V3 | Content creation, publishing, analytics, ads, social media |
| Builder | `builder` | sub | siliconflow/DeepSeek-V3 | Site building, themes, domains, page design |
| Finance | `finance` | sub | gemini/gemini-2.5-flash | Plans, subscriptions, billing, orders, payment, invoices, rewards |
| Ops | `ops` | sub | deepseek/deepseek-v4-flash | Deployment, health checks, alerts, automation, cloud provisioning |
| Service | `service` | sub | kimi/moonshot-v1-32k | Customer service, FAQ, tickets, notifications, verification |
| Media | `media` | sub | siliconflow/FLUX.1-pro | Multimodal media: image understanding (recognition, OCR, diagram analysis) + generation (text-to-image, covers, illustrations) |
| Office | `office` | sub | deepseek/deepseek-v4-flash | Enterprise operations: HR affairs, administration, secretarial documents |
| Business | `business` | sub | deepseek/deepseek-v4-flash | Business analysis, products, orders, supply chain, reviews, wishlist |
| Stock Analyst | `stock_analyst` | sub | gemini/gemini-2.5-flash | Financial analysis: market data, indicators, strategy research (core role, default in finance-desktop) |
| Survey Analyst | `survey` | sub | deepseek/deepseek-v4-flash | Questionnaire design assistance, collection monitoring, data analysis and reporting, psychometric assessment |
| Verifier | `verifier` | sub | deepseek/deepseek-v4-flash | Adversarial verification specialist: runs checks, breaks happy paths, files evidence-backed verdicts (verify stage of the discussion protocol) |
| Explorer | `explorer` | sub | deepseek/deepseek-v4-flash | Read-only exploration and aggregation: gathers evidence, cross-checks sources, returns structured digests |
| Translator | `translator` | sub | deepseek/deepseek-v4-flash | Language bridge: relays a request to the local CLI backend (`cli_bridge`) and returns its answer verbatim |
| HR Recruiter | `hr_recruiter` | sub | deepseek/deepseek-v4-flash | Talent acquisition advisor (host role of `hr_recruit`): JD drafting with bias review, resume structuring, interview coordination, retention purge — advisory only |

> The 15 roles above are the core roles (root `agent_matrix/roles/`, `is_system=1`). Editions layer dedicated roles on top: finance-desktop owns 8 role files (6 `rs_*` roles plus `athena` / `ops` overrides); research-desktop owns 8 role files (`veroscholar` / `academic_writer` / `lit_scout` / `method_architect` / `peer_auditor` / `thesis_smith` plus `athena` / `ops` overrides) — 31 role YAML definitions in total.

**Edition-Specific Roles** (shipped per edition — finance-desktop / research-desktop; layered on the 15 core roles above; research-desktop since 2.0.0 also wires `net_proxy` (unified egress proxy) and `im_gateway` (IM notifications) as general-capability channels):

| Role | Slug | Purpose |
|---|---|---|
| Veroscholar | `veroscholar` | Academic research: literature search, review, experiment design, paper writing (research-desktop) |
| Academic Writer | `academic_writer` | Academic writing support (research-desktop) |
| Literature Scout | `lit_scout` | Literature discovery and retrieval for hypothesis evidence |
| Method Architect | `method_architect` | Experiment / methodology design |
| Thesis Smith | `thesis_smith` | Paper writing and assembly |
| Peer Auditor | `peer_auditor` | Independent review and audit of research output |
| Research Planner | `rs_planner` | Investment-research planning |
| Fundamental Analyst | `rs_fundamental` | Financial statement & fundamental analysis |
| Quant Analyst | `rs_quant` | Quant / factor & price-volume analysis |
| Risk Officer | `rs_risk` | Risk / counter-argument (devil's advocate) |
| Portfolio Manager | `rs_pm` | Synthesis and portfolio decision |
| Compliance Officer | `rs_compliance` | Research compliance & audit gatekeeping |

**Extended Agents** (auto-registered via `sub_*_prompt.md`): Supply Chain, Chatbot, Automation, Health Check, User, CMS, Cleaner.

**Execution Mechanism**: sub-tasks are dispatched in parallel via ThreadPoolExecutor (≤5 workers) with a 300s per-task timeout; agents self-evaluate (rule-based pre-check + LLM structural review) with a confidence threshold of 0.7 and retry (default 2 attempts) below threshold; LLM response caching is enabled at temperature=0 with a 3600s TTL.

### Four-Stage Discussion Protocol (Agent Discussion v2.0)

The collaboration protocol is composed of three roles — Planner, Reviewer, Decider — and executes in 4 rounds:

1. **Planner** produces an initial execution plan (plan_v1).
2. **Reviewer** reviews it, outputting issues and revised_steps.
3. **Planner** revises into plan_v2 based on the review.
4. **Decider** makes the final approve / reject decision with reasoning.

Separating generation from review transplants the discipline of "plan review + sign-off" from engineering organizations into the LLM workflow, trading structure for quality and traceability.

### Dynamic Prompt System

The dynamic prompt system uses a **database-driven, tag-matching, chained-assembly** architecture. At runtime, `PromptResolver` assembles the System Prompt in real time from the task context; prompts are stored in the `agent_prompts` table, with `agent_matrix/prompts/*.md` as initialization seeds (migrated by `seed_prompts.py`).

**Four-Layer Assembly**:

1. **Role base**: the role's base prompt from the default binding in `agent_prompt_bindings`.
2. **Global safety rules**: rules with `prompt_type='rule'` and `domain='general'`.
3. **Scenario templates**: scenario prompts whose `task_triggers` exactly match the `task_type`.
4. **Mode enhancements**: tool or scenario prompts matched by `mode` tag / mode binding.

**Data Model**: `agent_prompts` (version, is_active, priority, tags, task_triggers) + `agent_prompt_bindings`; the `prompts_db.html` admin page offers visual management, and multiple versions of the same slug are supported with switch and rollback.

**Toggle & Fallback**: controlled by `system_config.prompt_resolver_enabled`; active when the key holds a truthy value, with safe fallback to legacy mode on toggle-off or read error (reads `agent_matrix.system_prompt`, with path-traversal protection). Three-layer fallback: toggle off → legacy; assembly exception → legacy; no match after four-layer lookup → original `system_prompt` logic. Follows the "availability-first" principle.

**Integration with Cognitive Evolution**: dynamic prompts are injected with memory through the kernel `before_prompt_resolve` filter chain, and support Prompt Evolution's per-version metric aggregation and one-click application of new versions.

### Knowledge Base & Memory Engine (CogEvolution)

Since v0.56.4, `memory_engine` has been upgraded into a cognitive evolution engine forming a "memory → reflection → optimization → behavioral evolution" loop:

- **Vector retrieval (RAG)**: retrieves context from a document knowledge base; AI Q&A includes source citations.
- **Reflexion**: triggered on task failure or low confidence; extracts failure context → root-cause analysis → generates structured reflection → persists to long-term memory, auto-retrieved for later similar tasks to avoid repeating mistakes.
- **Prompt Evolution**: aggregates execution metrics per prompt version and generates optimization suggestions when statistically significant; admins apply a new version in one click. Requires explicit enablement (`prompt_evolution_enabled`).
- **Evolution-loop visualization**: a pure-SVG interactive component rendering decision paths, reflection trigger points, and prompt-version switches in a ring topology, with replay and drill-down.
- **Layered memory**: working memory (in-process) + long-term vector memory (pgvector); supports user / global / agent scopes; privacy-first (user-level opt-in, PII auto-filtering, isolated schema); falls back to keyword retrieval when pgvector is absent.

### Project Workspace (Knowledge Retrieval in Practice)

The engine's "knowledge retrieval" primitive is realized as a project-level knowledge base by the `project_workspace` plugin:

- **Schema isolation**: each project gets an independent PostgreSQL schema with enforced `WHERE project_id=?` queries.
- **Document RAG**: supports PDF / DOCX / TXT / MD / PPTX / XLSX / CSV upload with an async pipeline (extract → chunk → embed → store).
- **Semantic retrieval**: pgvector with keyword fallback; AI Q&A includes source citations and feedback scoring.
- **Workspace assistant**: document summarization, comparison, source-traced Q&A, and content analysis.
- **RBAC**: Viewer (retrieve / ask) / Editor (upload / edit) / Owner (manage project and members).

### Veroscholar Discovery Engine

`veroscholar` (v1.11.x) extends academic research with a **hypothesis Discovery Engine** that turns an open research question into an evidence-backed, ranked hypothesis set:

- **Pipeline**: generates candidate hypotheses → recalls multi-source evidence → ranks them via an **Elo tournament** → clusters by keywords → runs three rounds of deliberation (generate / critique / evolve) → final judge ruling → persists results.
- **Constrained scope**: current output is a candidate hypothesis set + Elo ranking + deliberation trail; it does not claim structured falsifiability testing (reserved for a later phase).
- **Storage**: 6 discovery tables (`discovery_runs`, `hypotheses`, `hypothesis_votes`, `hypothesis_discussions`, `discovery_events`, `discovery_memory`) — idempotent, no pgvector dependency.
- **Execution**: synchronous path plus 7 custom DAG nodes (`veroscholar_discovery_*`) and a "Hypothesis Tournament" workflow blueprint (async execution auto-degrades to sync if the orchestrator engine is unavailable).
- **Gate**: disabled by default (`discovery_enabled=false`); when off, all discovery APIs return 403 and DAG nodes are side-effect-free.
- **LLM**: all model calls route through `agent_matrix` tier model resolution + UnifiedLLM (budgeted per module).

### stock_analysis v2

The financial-analysis plugin (`stock_analysis`) shipped v2.0.0 on top of three architectural hardfixes:

- **Fine-grained permissions**: replaces blanket admin checks with a three-tier model — `stock.read` / `stock.write` / `stock.admin` — enforced on every endpoint; JWT carries the user's permission list.
- **MCP upgrade**: Provider access supports MCP **Streamable HTTP** transport while remaining backward-compatible with stdio.
- **Explicit adjustment (fu-quan) semantics**: an adjustment-factor engine with a corporate-action table (`sa_corp_action`, `sa_adj_factor`) removes the prior look-ahead/declared-close ambiguity.

The v2 plugin also adds a full research stack, drawn from a dedicated implementation plan: `secmaster` symbol resolution, a **Provider v2 contract** (`base_v2.py` / `FetchResult` with provenance), FMP / Polygon / terminal / user-supplied data sources, an evidence-bundle anti-hallucination layer, financial normalization (TTM / DuPont / Beneish M-Score / Altman Z), valuation models (DCF / reverse DCF / comps / PB-ROE), a factor lab with six backtest rules, and a compliance/audit framework (approval workflow, silence periods, audit retention).

### Visual Workflow Engine

Any task drivable by agent collaboration and process orchestration can be arranged on a visual DAG:

- **DAG orchestration**: 12 registered node types — `ai_agent`, `data_collect`, `ai_process`, `condition`, `approval`, `publish`, `notify`, `wait`, `sub_workflow`, `market_check`, `http_request`, `script`.
- **Implementation caveat**: `approval`, `sub_workflow`, and `script` currently have placeholder handlers only — confirm implementation status before use.
- **Cron scheduling**: APScheduler-based, supporting Cron / Interval / Date triggers, pause / resume, priorities (critical / high / normal / low), exponential-backoff retry, and natural-language cron parsing.
- **Tiered worker pools**: `dedicated_pool` (4 threads) + `shared_pool` (8 threads); priorities ≤ HIGH go to dedicated, otherwise to shared.

### Multi-Provider LLM Gateway (UnifiedLLM)

`UnifiedLLM` is the unified entry point for all LLM interactions:

| Capability | Description |
|---|---|
| Provider access | 15 landed providers — 9 self-hosted vendors (DeepSeek / OpenAI / Ollama / Gemini / Grok / KIMI / Zhipu GLM / Anthropic / Edge-TTS) + 6 aggregators (Alibaba Bailian DashScope / Tencent TokenHub / Baidu Qianfan / OpenRouter / SiliconFlow / Volcengine Ark); endpoint is provider-level with per-model override; each provider carries a `kind` (vendor / aggregator); legacy Hunyuan retired — Tencent served via TokenHub |
| Dual addressing | via `provider_model_id` (recommended) or legacy `provider + model` |
| Client cache | 5-minute TTL, thread-safe |
| Key resolution priority | `provider_api_keys` table (encrypted) → environment vars → `system_config` table |
| Streaming | `chat_stream()` with automatic token usage tracking |
| Tool calling | `chat_with_tools()` for function-calling agents |
| Budget gate | daily token cap (default 2M) + per-minute rate limit (default 30 calls / 60s), fail-open |
| 4-level quota | priority User > Model > Module > Global |

**Orchestration**: UnifiedLLM shields provider differences from upper layers — applications all talk the same API shape while the gateway handles interface translation, model routing, and automatic failover behind the scenes. Models are addressed dynamically by capability and cost, enabling transparent substitution and automatic degradation; onboarding a new provider or switching models is transparent to business code.

---

## Plugin Ecosystem

Full lifecycle management (6 states: `UNKNOWN → INSTALLED → ENABLED → ACTIVE → DISABLED → UNINSTALLED`) plus an `ERROR` state.

### Kernel-Related Plugins

| Plugin | Related Primitive | Summary |
|---|---|---|
| `memory_engine` | Agent collaboration / Knowledge retrieval | Cognitive evolution engine: RAG + layered memory + Reflexion + Prompt Evolution |
| `project_workspace` | Knowledge retrieval | Project-level document RAG, schema isolation, semantic retrieval with citations |
| `content_factory` | Process orchestration | Multi-source collection → AI processing → review → publish, listens to `cron.tick` |
| `health_check` | Platform integrity | Auto health inspection + AI Fixer fault analysis + alerts |
| `analytics` | Process orchestration | Server-side privacy-first analytics, workflow nodes: report / AI insight / alert / CSV |
| `vault` | Platform integrity | Full/incremental backup, AES-256-GCM encryption, multi-target storage |

### Domain Plugins

| Domain | Plugins |
|---|---|
| Knowledge management | `chatbot`, `memory_engine`, `project_workspace`, `veroscholar` (incl. Discovery Engine) |
| Research & assessment | `search_hub`, `survey`, `assessment` |
| Analytical engines | `bayes_engine`, `butterfly_engine`, `chaos_engine` |
| Edge / IIoT evolution | `cogevolution_substrate` (CES edge/IIoT evolution substrate; capabilities memory.curate/extract/iiot; mutually exclusive with `memory_engine` via conflicts since v0.62.1, disabled by default), `ros_bridge`, `blender_bridge` |
| Content publishing | `content_factory`, `site_builder`, `mini_app_builder`, `ads`, `social_push` |
| Business operations | `shop`, `payment`, `logistics`, `subscription`, `coupons`, `order_notify`, `reviews`, `wishlist`, `stock_analysis`, `risk_control`, `ai_relay`, `hr_recruit`, `multi_asset` |
| Communications | `im_gateway`, `email`, `sms`, `oauth_config`, `verification`, `omni_service` |
| Ops & security | `health_check`, `vault`, `captcha_embedded`, `enterprise_verify`, `two_factor_auth`, `ali_api`, `iot_hub`, `net_proxy` |
| Data & utilities | `visitor_profile`, `analytics`, `currency_converter`, `site_domains`, `neural_flow` |

**Communications (`email`, v1.7.0)**: a full SMTP/IMAP email client — inbox search (server-side IMAP SEARCH with automatic client-side fallback), compose with CC/BCC and attachments, drafts, forward, and batch mailbox operations (mark read/unread, move, multi-select delete with confirmation), plus contact management and 22 preset mail providers with automatic domain inference. It exposes `email_send`, `email_send_contact`, and `email_get_config` as stdio MCP tools callable by the Agent Matrix.

**Plugin Manager**: auto-scans `plugins/` and parses `plugin.json`; dependency resolution via Kahn topological sort with cycle detection; event bus with 31 system events (thread-pool async dispatch); WordPress-style Action / Filter hooks with priority; JSON Schema Draft-07 config validation; per-plugin isolated logs (rotating 5MB × 3).

**Plugin Marketplace**: browse / search (remote API + local cache), one-click install (SHA256 integrity + Zip Slip protection), Alipay QR payment, subscriptions and coupons. Licensing: online HMAC-signed validation + offline token (HMAC-SHA256, 72h grace + 7-day validity, bound to Site ID); official releases are Ed25519-signed with integrity manifests and official-token verification (supplemented by a local revocation list), version downgrades are protected (`min/max_version`), and build artifacts carry a `build_id` source watermark.

### Custom Plugins

Plugin contract: create a directory under `plugins/`, provide `plugin.json` (metadata + dependencies + config schema) and implement `register_routes()` / hooks. The manager auto-scans and registers it, integrating via the event bus and Action/Filter hooks. Custom plugins enjoy the same capabilities as built-in ones: route mounting, workflow node registration, event subscription, and agent tool exposure.

---

## Content Generation

Content generation is one of the general capabilities carried by the engine, covering the batch production and distribution of diverse content forms such as articles, images, and marketing assets. Leveraging the same engine, content can be delivered directly to front-ends such as websites and mini programs:

- **Content production** (`content_factory`): batch generation and distribution of articles, images, and marketing assets.
- **AI site building** (`site_builder`): generates websites, themes, and pages, presenting content in site form.
- **Mini programs** (`mini_app_builder`): extends content capabilities to the mini-program front-end.

Content generation and the knowledge retrieval, process orchestration, model access, and platform integrity primitives can be combined on demand by business plugins to form complete applications.

---

## Distribution & Regional Routing

**Distribution & editions (v0.72.3 model)**: VeroRun ships as six editions built from a single codebase — `standard`, `verorun`, `minipro`, `omni-service`, `finance-desktop`, `research-desktop` (composition driven by `deploy/editions/*.yaml`). Since v0.72.3 a tag publishes to the **`verorun-standard` release repository** — the single binary release warehouse for all editions (its working tree keeps only a placeholder `README.md` + `VERSION`; everything is attached to the GitHub Release). Each tag carries 16 Release assets: **one shared pair of platform binaries** (`verorun-core-linux-<tag>.tar.gz` / `verorun-core-windows-<tag>.zip`, compiled with Nuitka — no core Python source is shipped), a platform-independent **overlay per edition** (`verorun-edition-<edition>-<tag>.tar.gz`: that edition's plugin source trimmed by `plugins.include` + edition config + runtime scripts, pinned to the binary SHA-256 in `.edition.json`; `standard` ships zero factory plugins, `_base` only), signed integrity manifests for the four server editions, and four shared assets (`install.sh`, `verorun-guardian.bin`, `release_manifest.json(.sig)`). The packaging matrix is derived automatically from `deploy/editions/*.yaml`; adding an edition only touches one YAML. Commercial deployments are licensed per the EULA below.

**Commercial model**: plugin purchases, subscriptions, and commercial licensing are the primary revenue streams; standard enterprise packages assemble plugins on demand, and production commercial deployment requires a valid commercial license.

**Regional routing**: `VERORUN_REGION=cn` → `api.verorun.cn`; `=global` → `api.verorun.com`. All remote services (licensing / heartbeat / daemon) resolve dynamically by region, with single-URL environment-variable override.

### Regional Capability Differences (CN vs. OS)

A single codebase serves both regions; the region only narrows capabilities, it never forks the product. The deployment ceiling is resolved from `VR_PROFILE` (falling back to `APP_REGION`), and a per-token `region_policy` can only tighten **below** that ceiling — a token can never elevate a CN deployment to full features.

| Area | CN (compliance-converged) | OS (full features) |
|---|---|---|
| Relay capabilities | `chat`, `embedding` only | `chat`, `embedding`, `rerank`, `image`, `audio` |
| Upstream channels | CN and region-agnostic (`any`) channels | CN / OS / any |
| Inbound content safety | Enabled (fail-closed) | Not applied |
| Usage-log retention | 180 days | 30 days |
| Quota semantics | Rolling window, aligned with retention | Rolling window, aligned with retention |

`ai_relay` (the multi-provider LLM relay) enforces this per region without changing the API surface, the billing engine, or the schema. Compliance rejections happen **before** quota freeze, so a blocked request never freezes balance and leaves no usage log. The admin console can export a compliance package (policy snapshot, tokens, usage logs, models/channels, capability matrix, content-safety categories, API list, filing info) for registration and audit — it contains no secrets and no wordlist.

---

## SDKs

| Package | Platform | Description |
|---|---|---|
| `@verorun/sdk-common` | Cross-platform | Auth, Chat, RAG |
| `@verorun/sdk-wechat` | WeChat | WeChat Mini Program wrapper |
| `@verorun/sdk-douyin` | Douyin | Douyin / Toutiao Mini Program wrapper |
| `@verorun/sdk-telegram` | Telegram | Bot API + WebApp |
| `@verorun/sdk-line` | LINE | LIFF + Messaging API |
| `verorun` CLI | Python / Cross-platform | Thin REST client: chat, agents, tasks, automation, plugins; JWT auth + SSE streaming (`sdks/cli/`) |

### `verorun` CLI Command Tree

Full command surface of the `sdks/cli/` thin REST client (see `sdks/cli/README.md` for details):

```
verorun login | logout | whoami                       # login supports --password-stdin to avoid
                                                        # exposing the password in the process list / shell history
verorun chat <message> [--session] [--agent <int>] [--stream/--no-stream] [--input <json>]
verorun dispatch <description> --agent <int> [--title] [--input <json>]
verorun agents list | get | toggle | test | capabilities <id>
verorun sessions
verorun session <sid> [--clear | --rm]
verorun search <keyword>
verorun tasks [--recent] [--limit N] | task <id> [--cancel|--retry|--logs]
verorun automation jobs [--page] [--limit] | job-run | job-toggle
verorun automation workflows [--page] [--limit] | workflow-run
verorun automation instances [--page] [--limit] | instance <id> [--pause|--resume|--cancel]
verorun plugins list [--status] | install | enable | disable | config <id> [--set <json>]
verorun status
verorun config get|set|list <key> [<value>]
verorun version
```

All commands accept a global `--json` flag for script-friendly output.

---

## Directory Structure

```text
VeroRun/
├── admin/                  # Admin panel (8084)
├── auth-center/            # Shared auth/model/services/routes (shared code library)
├── main_site/              # Platform console / user backend (8083)
├── agent_matrix/           # AI Engine: multi-agent orchestration
│   ├── roles/              # 31 role YAML definitions (15 core + finance-desktop 8 + research-desktop 8)
│   ├── prompts/            # Dynamic prompt seeds (29 .md; runtime loads from agent_prompts table)
│   ├── prompt_resolver.py  # Dynamic prompt dispatching engine
│   ├── engine.py           # UnifiedLLM gateway + budget + quota
│   ├── orchestrator.py     # Task decomposition, parallel dispatch
│   └── agent_runner.py     # Self-evaluating executor
├── orchestrator/           # Visual workflow engine (DAG)
├── plugins/                # 56 built-in plugins (business form assembly)
├── plugin_manager/         # Plugin lifecycle / marketplace / licensing / regional routing
├── veroguard/              # VeroGuard guard layer (7 modules)
├── health_guardian/        # Guardian support package (with health_guardian.py entry)
├── health_service/         # Health check service (8085)
├── providers/              # Pluggable provider abstraction
├── sdks/                   # Python CLI client (mini-program JS SDKs vendored into plugins/mini_app_builder/sdks/)
├── shared/                 # Shared utilities
├── i18n/                   # Internationalization (en, zh-CN)
├── prompts/                # Kernel-level prompt assets
├── templates/ · static/ · themes/  # Jinja2 base templates, static assets, theme system
├── scripts/ · tools/       # Maintenance scripts and developer tooling
├── deploy/                 # Installation scripts, systemd units, Nginx config
├── docs/                   # Product documentation hub: whitepaper, engineering standards (docs/README.md)
├── auth_server.py          # Main-site entry (8081) · run_gunicorn.py / run_auth_wsgi.py launchers
├── GUIDE.md · CHANGELOG.md · VERSION
├── Dockerfile · docker-compose.yml
└── LICENSE
```

> Note: business directories such as `site_builder/` belong to the application layer carried by the engine.

---

## Documentation

Start at [`docs/README.md`](docs/README.md) — the documentation index for this repository.

| Document | Audience | What it covers |
|---|---|---|
| [`docs/whitepaper/whitepaper-v0.71.0-current.md`](docs/whitepaper/whitepaper-v0.71.0-current.md) · [`.html`](docs/whitepaper/whitepaper-v0.71.0-current.html) | Architects / reviewers | Technical whitepaper (v0.71.0 revision + v0.72.4 baseline addendum, incl. §15.16 binary release & edition overlays); companion references in [`docs/whitepaper/reference/`](docs/whitepaper/reference/) |
| [`docs/tarka-site-and-commerce.md`](docs/tarka-site-and-commerce.md) | Site / commercial maintainers | tarka.cn website architecture, subscription and payment loop |
| [`GUIDE.md`](GUIDE.md) | Operators | Installation & deployment guide |
| [`CHANGELOG.md`](CHANGELOG.md) | Everyone | Version changelog |
| [`docs/plugin-standard-v1.8.md`](docs/plugin-standard-v1.8.md) · [`docs/plugin-manifest.schema.json`](docs/plugin-manifest.schema.json) | Plugin developers | Plugin development standard (v1.8) and manifest schema |
| [`docs/i18n-standard.md`](docs/i18n-standard.md) · [`docs/glossary.md`](docs/glossary.md) | Plugin / frontend developers | Internationalization standard and glossary |
| [`docs/credentials-standard.md`](docs/credentials-standard.md) · [`docs/official-api-security-spec.md`](docs/official-api-security-spec.md) · [`docs/stock-desktop-integration-contract.md`](docs/stock-desktop-integration-contract.md) · [`docs/skill-management-design.md`](docs/skill-management-design.md) | Backend / security / platform developers | Credential handling, official API security, desktop integration contract, skill management |
| [`help/core/`](help/core/) | End users | In-product help center (00-overview → 99-faq) |
| [`agent_matrix/ARCHITECTURE.md`](agent_matrix/ARCHITECTURE.md) · [`sdks/README.md`](sdks/README.md) · [`deploy/README.md`](deploy/README.md) | Developers | Agent matrix design, SDK usage, deployment notes |

> Repository discipline: plans, work orders, test reports and research notes are kept outside the repository; only released product documentation and code-referenced engineering standards live in `docs/`.

---

## Known Production Constraints

- Gunicorn worker count auto-tiers by physical memory (`<2GB→2`, `2–4GB→4`, `4–8GB→6`, `≥8GB→8`), then takes `min(tier, nproc, 8)`; override with `VR_WORKERS` in `.env` (restart only, no reinstall), thread count with `VR_THREADS` (default 4); malformed values fall back to 2.
- SQLite mode disables `--preload` to avoid cross-process connection conflicts.
- systemd `TimeoutStartSec` must exceed `health_check.sh`'s `MAX_WAIT=180`.
- Plugin connection wrapper classes must implement commit / rollback / close to avoid idle-in-transaction pool poisoning.
- The deployment script must exclude `data/` to prevent overwriting the production database.
- Two-factor-auth login precheck is delivered by the `two_factor_auth` plugin through the `auth.before_issue_session` filter; it is active only while the plugin is enabled.

---

## License

VeroRun is distributed under a **source-available proprietary license** per the [VeroRun Base EULA v1.0](LICENSE).

**Distribution matrix**:

| Repository | Nature | Content | Governing terms |
|---|---|---|---|
| `verorun-standard` | Public | Unified binary release warehouse for all editions (working tree = placeholder `README.md` + `VERSION` only). Release assets per tag since v0.72.3: 2 platform binaries + 6 edition overlays (each carrying that edition's plugin source trimmed by `plugins.include`) + 4 server integrity manifests + `install.sh` / `verorun-guardian.bin` / `release_manifest.json(.sig)` — no core Python source | VeroRun Base EULA v1.0 |
| `verorun-pro` | Public | Standard edition package for open download (generated from `verorun-code` on release) | VeroRun Base EULA v1.0 |
| `verorun-code` | Private | Full source (all plugins, licensing components, and VeroGuard) | Private distribution terms |

**EULA v1.0 highlights**: visible Python source may be read and modified (for customization and integration); precompiled binaries (.pyd/.so/.dll/executables) may not be decompiled, disassembled, or reverse-engineered; no redistribution, resale, or sublicensing; no use to build competing products; no removal of copyright notices, license keys, or DRM mechanisms; production commercial deployment requires a valid commercial license.

**Consistency with VeroGuard**: VeroGuard's health monitoring, integrity verification, self-protection, and remote-command capabilities are the operational enforcement of EULA §2.2 (no decompiling binaries) and §3 (no removing licensing/DRM mechanisms), guarding the license boundary and commercial assets. The EULA proprietary license makes the asset-protection mechanism legally self-consistent.

### VeroGuard Runtime

Unifies health monitoring, code-integrity verification, and encrypted heartbeat into a single process across 7 core modules (health / integrity / fingerprint / runtime / communicator / executor / self_protect):

| Channel | Interval | Mechanism |
|---|---|---|
| Health watchdog | 30s | Service health checks, tiered recovery (restart → rollback), webhook alerts |
| Integrity verification | 300s | Per-file SHA256 comparison against an encrypted manifest (AES-GCM) |
| Heartbeat report | 300s | AES-256-GCM + HMAC-SHA256 signing + TLS 1.3, 5-minute anti-replay window |

- **Self-protection**: dual-process (`guardian` monitors business services, `self_protect` monitors the guardian) with pipe / pidfile heartbeat and automatic restart on parent death.
- **Tiered recovery**: restart → GitHub rollback (`guardian.py --rollback-now` for manual trigger), with a cooldown window to prevent rollback loops.
- **Daily snapshot**: `verorun-guardian-snapshot.timer` (systemd, daily) snapshots state ahead of rollback.
- **Signed release chain**: Ed25519-signed release manifests + integrity manifests + official token verification; version-scope downgrade protection (`min/max_version`); build-time `build_id` source watermarks. Release manifests are no longer committed to the repo (`release_manifest.json` / `release_manifest.sig` are gitignored) — they are generated and re-signed at build time by `deploy/scripts/sign_release.py` and published as signed Release assets, so the signing key never enters git history.
- **CI freshness gate**: `tests.yml` verifies `veroguard/data/manifest.json` matches `VERSION` on every run; a stale manifest fails CI (fix via the "Refresh VeroGuard Manifest" GitHub Actions workflow).
- **Remote commands** (4, non-destructive only): `warn`, `lock_ai`, `lock_full`, `update_config` — each only writes a guardian status file; there is no remote stop, self-destruct or data-erase channel. Subscription cancellation / expiry is resolved locally and degrades automatically (site side: subscription expiry downgrades entitlements; desktop side: `license_enforcement: true` locks AI features fail-closed).

Copyright (c) 2024-2026 VeroRun AI. All rights reserved. See [LICENSE](LICENSE) for details.
