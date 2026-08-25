# Kong AI Gateway vs. TrueFoundry

**Evaluation date:** 25 August 2026
**Context:** Existing Kong Operator + Kong Gateway footprint; evaluating an AI/LLM/agent control layer.

> **Source note:** Product facts below are drawn from vendor documentation, release notes, and press announcements. A meaningful share of the head-to-head material published on this topic is TrueFoundry's own comparison marketing; where a claim comes only from a vendor's own page (performance numbers, "unlimited", "sub-3ms"), it is labeled as such and belongs on the POC verification list in §8, not in a decision.

---

## 1. Executive Summary

Both products solve the same core problem — a governed choke point between your applications and LLM providers, MCP servers, and agents — but they arrive from opposite directions.

**Kong** is an API gateway company that added AI as a set of plugins on its existing data path. AI traffic becomes just another protocol governed by the same consumers, routes, plugins, and RBAC you already run. **TrueFoundry** is an AI platform company whose gateway is one surface of a broader stack that also includes model deployment, prompt management, and an agent/skills registry. It is AI-native and ships more of the agentic-era product surface today, but it is a Series A company and a second control plane to operate.

Given that you already run Kong Operator and Kong Gateway, the honest framing is not "which gateway wins" — it is **"is Kong's AI feature set close enough that consolidating beats adding a vendor?"** For LLM routing, guardrails, cost control, and MCP *traffic*, it is. For MCP *registry*, agent registry, skills, and prompt lifecycle, it currently is not.

### Why we'd choose Kong AI Gateway

- **Zero new data plane.** AI plugins ship in the Kong Gateway binary you already run. Enable them with `KongPlugin` CRDs through Kong Operator — same GitOps repo, same CI, same decK workflow, same on-call runbook.
- **One data path for everything.** REST/gRPC APIs, LLM traffic, MCP tool calls, and A2A agent traffic all traverse the same proxy with the same authN/Z, mTLS, rate limits, audit logs, and secret management (Vault/AWS/GCP/Azure).
- **Your team already has the skills.** Consumers, plugin ordering, upstream health checks, declarative config — no new mental model, no second product to learn under incident pressure.
- **Genuinely strong cost governance.** `ai-rate-limiting-advanced` enforces *dollar* budgets per consumer or tier (not just token counts), computing real cost from provider-reported token usage and returning 429 at the cap. Konnect adds an auto-updated LLM price database plus showback/chargeback and Stripe/ERP metering.
- **Deep guardrail catalog.** Prompt guard, semantic prompt guard, PII sanitizer (20 categories / 9 languages), semantic response guard, plus first-party integrations with Azure Content Safety, AWS Bedrock Guardrails, GCP Model Armor, and Lakera — with a custom-guardrail escape hatch.
- **Vendor durability.** Kong is past $100M ARR, ~879 employees, 700+ enterprise customers, and one of the most-deployed OSS gateways in existence. Procurement and vendor-risk review are non-events.
- **Best-in-class API→MCP conversion.** `ai-mcp-proxy` turns APIs Kong already fronts into MCP servers from their schemas — no code, no LLM in the loop. If your MCP strategy is mostly "expose our existing internal APIs to agents," Kong is uniquely well-positioned because it already has those schemas.
- **Complexity-aware routing exists.** `ai-proxy-advanced` can delegate model selection to NVIDIA NeMo Switchyard's `stage_router`, routing on task complexity, cost, latency, and quality with tunable confidence thresholds.
- **Deployment freedom.** AI plugins work in Konnect, self-managed hybrid, fully self-hosted, DB-less, and Kubernetes — no feature cliff on the *proxy* side.

### Why we'd choose TrueFoundry

- **The agentic surface is further along.** A real **Agent Registry** (register agents built on Bedrock, Vertex, LangGraph, custom HTTP, or A2A without rewriting them) and a **Skills Registry** (versioned, GitOps-managed reusable agent skills) exist as shipped products. Kong has no equivalent.
- **MCP registry is production, not preview.** Remote, hosted, local (managed stdio with injected env/credentials), and *virtual* MCP servers; tool-level RBAC; tool filtering; OAuth 2LO/3LO with federated IdPs; pre/post-tool guardrails; full tool-usage audit trails. Kong's MCP Registry is a Konnect **tech preview** announced in February 2026.
- **LLM observability is in the box.** Request/response log storage and inspection, per-request agent-workflow trace views, TTFT and P50/P90/P99 latency, and cost attribution by metadata — running inside your own environment on ClickHouse. With Kong you get excellent telemetry, but the payload-level inspection UI is either Konnect or something you assemble yourself.
- **Full prompt lifecycle.** Prompt management with versioning and a playground. Kong has prompt *templating* and *decoration* plugins; it does not have a prompt registry or playground.
- **Deployment model designed for data residency.** Control plane and gateway plane deploy independently: SaaS, SaaS-with-your-storage, gateway-plane-only in your VPC, full self-hosted, or air-gapped. The `tfy-agent` dials out only — no inbound ingress to your compute planes — and per their docs only login emails and request-volume counts leave the environment.
- **One vendor for gateway + model serving.** If you also need to host open-weight models (Llama, Mistral) on your own GPUs with the same policies, RBAC, and observability as hosted providers, TrueFoundry covers both. Kong governs traffic to self-hosted models but does not run them.
- **Transparent entry pricing.** Published tiers ($0 / $499 / $2,999 / custom) let you model cost before talking to sales. Kong's AI entitlements on Konnect Plus are capped (5 unique LLM models) and everything beyond is custom-quoted.
- **Declarative AI-native config.** Load balancing, fallback chains, and retry policy live in a single tenant-level YAML routing config evaluated first-match-wins — arguably a cleaner mental model for AI routing than composing gateway plugins.

### Recommendation

**Default to Kong, with a scoped exception.** Turn on Kong AI Gateway for LLM proxying, guardrails, token/cost budgets, and MCP traffic — that work is small, reuses your Operator/GitOps pipeline, and needs no new vendor. Then run a time-boxed evaluation on the two things Kong genuinely does not have today: **agent + skills registry** and **production MCP registry with tool-level RBAC**. If those are near-term requirements rather than 2027 problems, add TrueFoundry as a layer *behind* Kong (§5.2) rather than replacing Kong. Replacing a working Kong estate with TrueFoundry is not a serious option — TrueFoundry is not a general-purpose API gateway.

---

## 2. Product Overviews

### 2.1 Kong AI Gateway

**History.** Kong Inc. traces to Mashape (founded 2009, API marketplace, launched publicly 2012). The Kong open-source gateway was released in 2015; after Mashape sold its marketplace assets to RapidAPI in 2016, the company rebranded to Kong Inc. in August 2017. Kong AI Gateway launched with Kong Gateway 3.6 in February 2024, with the initial AI plugins open-sourced. The feature line has moved quickly since:

| Release | AI capability added |
|---|---|
| 3.6 (Feb 2024) | AI Gateway launch: `ai-proxy`, prompt template/decorator/guard, initial multi-LLM support |
| 3.8 | Semantic caching, semantic routing, semantic guardrails |
| 3.10–3.11 | MCP traffic gateway, `ai-mcp-proxy` (API→MCP), `ai-mcp-oauth2` |
| 3.12 | MCP traffic audit logs and metrics |
| 3.13 | GenAI OpenTelemetry span attributes |
| 3.14 | `ai-a2a-proxy` — Agent Gateway for A2A protocol traffic |
| Feb 2026 | Kong MCP Registry in Konnect (**tech preview**), AAIF-aligned |

**Architecture.** Kong Gateway is an Nginx/OpenResty proxy with a Lua plugin runtime. AI Gateway is not a separate product or binary — it is a plugin family (`ai-proxy`, `ai-proxy-advanced`, `ai-rate-limiting-advanced`, `ai-semantic-cache`, guardrail plugins, `ai-mcp-proxy`, `ai-a2a-proxy`, …) enabled on the same Services and Routes as everything else. Control plane is either **Konnect** (Kong's SaaS) or self-managed (Admin API + Kong Manager, with Postgres or fully DB-less declarative config). On Kubernetes, Kong Operator and the Ingress Controller drive it declaratively via CRDs and Gateway API.

**Philosophy.** AI traffic is a protocol problem, not a new category. Reuse the existing governance primitives — consumers, credentials, plugin chains, health checks, audit logs — and extend the same data path to cover LLM, MCP, and A2A. The payoff is one enforcement point and one operational model; the cost is that AI-lifecycle concerns (prompt versioning, agent inventory, model hosting) sit outside Kong's scope by design.

**Maturity & customers.** Kong Inc. surpassed $100M ARR, employs roughly 879 people (2026), and supports 700+ businesses including a large share of the Fortune 500 and major financial institutions; the OSS gateway has ~100M downloads and ~800k trackable active instances. The *AI-specific* surface is younger — roughly 2.5 years — and the newest pieces (MCP Registry, A2A) are preview or first-release.

### 2.2 TrueFoundry

**History.** Founded 2021 by Anuraag Gutgutia, Abhishek Choudhary, and Nikunj Bajaj; headquartered in San Francisco with engineering in India. It began as a Kubernetes-native ML platform (training, deployment, model serving) and expanded into AI Gateway, MCP Gateway, and an agent platform as the market moved. It raised a **$19M Series A led by Intel Capital** (announced February 2025), with Eniac Ventures, Peak XV's Surge, and Jump Capital participating — roughly **$21M total** raised.

**Architecture.** A split control plane / data plane design:

- **Control plane** — Kubernetes + Postgres + blob storage. Owns configuration: models, users, API keys, rate limits, budgets, routing rules, registries.
- **Gateway (data) plane** — horizontally scalable stateless gateway pods, **NATS** for real-time config and metric distribution, **ClickHouse** (blob-backed) for request/response logs and metrics, plus an aggregation service that computes rate-limit and budget counters.
- **`tfy-agent`** on compute planes has no ingress; it dials out and holds a persistent encrypted connection, so private/cross-VPC clusters work without inbound exposure.
- **Request path is dependency-free.** Auth, authorization, rate limiting, and load balancing are in-memory; logging and metrics are queued asynchronously so a backlog never blocks a request. Config syncs over NATS with an HTTP fallback and a 10-minute reconcile to prevent drift.

TrueFoundry publishes ~3–4 ms added latency and 350+ RPS per vCPU (1 vCPU / 1 GB pod), scaling horizontally from there. *Note:* the architecture docs describe the gateway pods as built on the Hono framework, while agent-gateway marketing describes a Rust data plane — worth clarifying with the vendor which component is which.

**Philosophy.** The gateway is the enforcement surface of an AI *platform*. Registries (models, prompts, MCP servers, agents, skills) are first-class product objects, not catalog entries bolted onto an API portal. Configuration is declarative YAML applied at the tenant level, first-match-wins, GitOps-friendly.

**Maturity & customers.** ~5 years old as a company, Series A, with the gateway product roughly 2–3 years old. Named customers include Siemens Healthineers, ResMed, NVIDIA, Cargill, Mavenir, Aviva, Whatfix, Automation Anywhere, Games24x7, Wadhwani AI, and Aviso; the company claims 10B+ requests/month across the platform and 4x YoY customer growth. Smaller install base and shorter operating history than Kong — a real procurement consideration, not a disqualifier.

### 2.3 Company profile side by side

| | **Kong** | **TrueFoundry** |
|---|---|---|
| Founded | 2009 (as Mashape); Kong OSS 2015; Kong Inc. 2017 | 2021 |
| Funding stage | Late stage, >$100M ARR, ~$2B valuation | Series A, ~$21M total raised |
| Headcount | ~879 (2026) | Startup scale (double-digit to low hundreds) |
| Core identity | API connectivity platform | AI/ML platform |
| AI gateway GA since | Feb 2024 (Kong 3.6) | ~2023 |
| Customer base | 700+ enterprises, heavy F500/financial services | Fortune 500 + AI-forward enterprises (Siemens Healthineers, ResMed, NVIDIA, Cargill, Aviva) |
| OSS footprint | Very large (Apache-2.0 core, ~100M downloads) | Limited — commercial platform |
| Vendor risk | Low | Moderate — diligence the balance sheet, escrow, and support SLAs |

---

## 3. Deployment & Operating Model

This is where the decision gets sharpest, because **Kong's AI *proxy* features are deployment-agnostic but Kong's AI *management* features are not.**

| Dimension | **Kong AI Gateway** | **TrueFoundry** |
|---|---|---|
| Fully managed SaaS | Konnect (SaaS control plane) | Multi-region managed SaaS |
| Hybrid (SaaS CP + your DP) | **The default model.** Konnect CP + self-hosted data planes in your VPC/K8s | Yes — SaaS control plane + gateway plane in your VPC ("BYOC") |
| SaaS with customer-owned storage | Not offered as such | Yes — logs/metrics land in your storage |
| Fully self-hosted (both planes) | Yes, but via separate **Gateway Enterprise** licensing rather than Konnect | Yes — control plane + gateway plane on your K8s |
| Air-gapped | Supported for the gateway; Konnect-dependent features unavailable | Explicitly supported architecture (all runtime dependencies inside the enclave) |
| DB-less / declarative | Yes — DB-less + decK | Config-driven via control plane; YAML routing config |
| Kubernetes-native | Kong Operator + Ingress Controller, Gateway API, CRDs | Helm-installed control/gateway planes; K8s-native by design |
| Runtime dependencies | Nginx/OpenResty; Postgres (or DB-less); Redis for some advanced plugins/caching | K8s, Postgres (CP), NATS, ClickHouse + blob storage (GP) |
| Data that leaves your environment | Nothing on the data path in self-managed mode; Konnect receives analytics/config metadata | Per docs: login emails and request-volume metrics to a global auth server only |
| Multi-region / cross-region | Data planes anywhere; Konnect CP is regional SaaS | Explicitly designed for cross-region gateway planes managed from one CP |
| Cost of self-hosting | Existing Kong DP cost; add Redis/vector store for semantic features | Vendor estimate ~$600/mo infra for gateway plane; ~$800–1,000/mo for CP + GP, plus platform fees |

### The Konnect dependency — read this carefully

If your target is **fully self-managed with no Kong SaaS**, you keep every AI *plugin* (routing, load balancing, guardrails, PII, token/cost rate limiting, MCP proxy, A2A proxy, OTel spans) but you **do not get**:

- Konnect **AI Analytics** dashboards (token consumption, cost, latency, error-rate trends, traffic maps)
- Konnect **Metering & Billing** cost analytics, including the auto-updated per-model LLM price database and showback/chargeback
- Konnect **MCP Registry** (Konnect Labs tech preview)
- Konnect **Service Catalog** as the system of record for AI assets

In that scenario you must build the analytics layer yourself on Prometheus + OTel + your warehouse. TrueFoundry ships that layer as part of the self-hosted product. **If a self-hosted-everything mandate is firm, this is the single strongest argument for TrueFoundry** — and conversely, if Konnect is acceptable, most of that argument evaporates.

---

## 4. Feature Comparison

### 4.1 LLM routing and load balancing

| Capability | **Kong AI Gateway** | **TrueFoundry** |
|---|---|---|
| Unified API | `ai-proxy` normalizes to a common schema across providers | Single OpenAI-compatible endpoint; native OpenAI/Anthropic SDK compatibility |
| Provider / model coverage | Native support for major providers (OpenAI, Azure OpenAI, Anthropic, Bedrock, Vertex/Gemini, Cohere, Mistral, Llama/self-hosted) + generic HTTP targets | 30+ providers, 1,000–1,600+ models claimed (OpenAI, Anthropic, Vertex, Bedrock, SageMaker, Azure AI Foundry, Cohere, Mistral, Groq, self-hosted) |
| Modalities | Chat/completions, embeddings, streaming; audio/voice pipelines documented | Chat, embeddings, images, audio, rerank, batch, realtime |
| Load balancing algorithms | Round-robin, weighted, consistent hashing, **lowest-latency**, **lowest-usage (token-aware)**, **semantic** — via `ai-proxy-advanced` | Weight-based, **latency-based**, **priority-based**, **geo-aware** |
| Semantic routing | **Yes** — embedding-based routing of prompts to the best-suited model | Not documented as a first-class routing mode (semantic *caching* is) |
| Complexity-based routing | **Yes** — `ai-proxy-advanced` delegates model selection to NVIDIA NeMo Switchyard (`stage_router`), evaluating task complexity, cost, latency, and quality with tunable confidence thresholds | Cost/quality-aware routing is discussed in vendor material; **confirm whether it is a shipped gateway primitive** |
| Config surface | `KongPlugin` CRDs / decK / Admin API / Konnect UI | Tenant-level YAML routing config (first-match-wins) via CLI + GitOps, plus UI |
| Per-consumer model access | Yes — consumer- and route-scoped plugin config | Yes — RBAC + scoped virtual API keys per team/app |

**Read:** Kong has the richer *algorithm* menu and the only clearly documented complexity-router integration, though that one leans on an external NVIDIA decision service. TrueFoundry's routing is simpler but expressed more coherently — one YAML object covering balance, retry, and fallback instead of a composed plugin chain.

### 4.2 Failover, retries, and resilience

| Capability | **Kong** | **TrueFoundry** |
|---|---|---|
| Multi-target failover | `ai-proxy-advanced` fails over across model/provider targets | Explicit fallback chains — ordered list of models to try |
| Retry policy | Kong core upstream retries + plugin-level behavior | Per-target `retry_config`: attempts, delay, retryable status codes (default 429/500/502/503) |
| Fallback trigger control | Target/plugin config | Separate `fallback_status_codes` list — move on when retries won't help |
| Health checks / circuit breaking | Kong upstream active + passive health checks, circuit breaker | In-memory target health from recent performance (drives latency-based LB) |
| Cross-provider failover | Yes | Yes |
| Streaming support | Yes | Yes (incl. realtime APIs) |
| Stated availability | Standard Kong HA (stateless DPs, DB-less capable) | 99.99% uptime claim with centralized failover (vendor claim) |

**Read:** Functionally close. TrueFoundry's separation of *retry* from *fallback* semantics is the cleaner design for LLM traffic, where a 429 and a 500 warrant different responses. Kong can express the same intent but it is spread across upstream config and plugin config.

### 4.3 Cost, budgets, and usage analysis

| Capability | **Kong** | **TrueFoundry** |
|---|---|---|
| Token accounting | Reads provider-reported prompt/completion/total tokens per response | Token usage tracked per request |
| Token rate limiting | `ai-rate-limiting-advanced` — per consumer, tier, model, route | Token-based quotas per user/service/endpoint |
| **Dollar budget enforcement** | **Yes** — cost-based limiting: `(prompt_tokens × input_cost + completion_tokens × output_cost) / 1e6` deducted from a consumer's budget; 429 at the cap (e.g. $10/hr standard, $100/hr premium) | **Yes** — cost-based quotas and budget controls to prevent runaway spend |
| Price data | Konnect ships an auto-updated per-model LLM price database, with custom overrides | Cost tracking with per-model pricing |
| Cost attribution | Per consumer/route/model; Konnect cost analytics | Per team/user/model/application, filterable on custom metadata |
| Showback / chargeback | Yes, incl. Stripe/ERP metering integration (Konnect) | Cost attribution across teams |
| Budget alerts | Via your monitoring stack | Alerts on higher tiers |
| Self-hosted parity | Enforcement yes; **analytics UI requires Konnect** | Full analytics in your own deployment |

**Read:** Kong's *enforcement* is excellent and arguably better documented than TrueFoundry's — real currency budgets with tiered consumers is a mature feature. The gap is presentation: Kong's cost dashboards live in Konnect. TrueFoundry gives you enforcement *and* the reporting UI wherever you deploy it.

### 4.4 Guardrails and content safety

| | **Kong** | **TrueFoundry** |
|---|---|---|
| Prompt allow/deny | `ai-prompt-guard` (regex/allow-deny lists) | Input scanning policies |
| Semantic topic filtering | `ai-semantic-prompt-guard` | Prompt-injection and policy-violation scanning |
| PII detection/redaction | `ai-pii-sanitizer` — 20 categories, 9 languages | PII filtering; Presidio-based via Guardrails AI validators |
| Response validation | `ai-semantic-response-guard`; `ai-llm-as-judge` | Output scanning |
| Toxicity / moderation | Via Azure Content Safety, AWS Bedrock Guardrails, GCP Model Armor, Lakera Guard plugins | Detoxify/ProfanityFree validators; OpenAI Moderation, AWS Guardrails, Azure Content Safety integrations |
| Secrets detection | Not a named plugin | `SecretsPresent` (Yelp detect-secrets) via Guardrails AI bundle |
| NeMo Guardrails | Not first-party (NeMo Switchyard is for routing, not guardrails) | Reference integration — NeMo wrapped in a FastAPI service registered as a custom HTTP guardrail |
| Custom guardrails | `ai-custom-guardrail` → your service | Custom HTTP guardrail interface + reference implementations repo |
| **Guardrails on MCP tool calls** | Not documented as a distinct capability | **Yes** — pre/post-tool guardrails on MCP invocations |
| Execution model | In-gateway Lua plugins (+ outbound calls to cloud safety services) | Lightweight in-gateway checks; heavy validators run as separate services the gateway calls, keeping the data plane stateless and CPU-bound |

**Read:** Kong's catalog is broader and more of it runs natively in the proxy. TrueFoundry's differentiator is applying guardrails to **agent tool calls**, not just prompts and completions — which matters a great deal once agents can take actions rather than just emit text. Both architectures let you plug in your own validator service, so neither is a dead end.

### 4.5 MCP: traffic gateway and registry

| Capability | **Kong** | **TrueFoundry** |
|---|---|---|
| Proxy remote MCP servers | Yes — MCP traffic gateway (GA) | Yes |
| API → MCP conversion | **`ai-mcp-proxy`** — converts API schemas to MCP tool definitions, no code and no LLM; can aggregate multiple APIs behind one MCP endpoint | OpenAPI → MCP conversion |
| Host/manage MCP servers | Proxy/expose, not host | **Hosted** and **managed local (stdio)** servers with injected env vars and credentials |
| Virtual MCP servers / tool filtering | Not documented | **Yes** — virtual servers, curated per-tenant tool sets |
| MCP registry | **Kong MCP Registry — tech preview** (Feb 2026), `mcp_registry` as a first-class Konnect Catalog entity, AAIF-aligned. **Konnect only.** | **Production** central registry with instant discovery, curated for multi-tenant environments |
| MCP auth | `ai-mcp-oauth2` (OAuth2, Okta examples documented) | OAuth 2LO/3LO, federated identity providers, centralized credential management |
| **Tool-level RBAC** | Route/consumer-level controls; per-tool authorization not documented | **Yes — tool-level RBAC** |
| Approval workflows for sensitive tools | Not documented | Yes |
| MCP observability | Session IDs, JSON-RPC method calls, payloads, latencies, errors; metrics + audit logs (3.12+) | Tool-usage audit trails; request rate, latency, failure metrics |
| Client onboarding | Standard MCP endpoints | Single config point for VS Code, Cursor, Claude Code; dynamic tool discovery |

**Read:** This is TrueFoundry's clearest lead. Its MCP registry is a shipped, governed product with per-tool authorization; Kong's is a tech preview tied to Konnect. Kong's counter-strength is real, though: if most of the tools you want to expose are APIs Kong already proxies, `ai-mcp-proxy` turns your existing schema inventory into MCP servers with no new code — a shortcut TrueFoundry can't match because it doesn't already hold your API estate.

### 4.6 Agent registry and agent-to-agent traffic

| Capability | **Kong** | **TrueFoundry** |
|---|---|---|
| Dedicated agent registry | **No** — agents governed through Konnect Service Catalog + MCP Registry | **Yes — Agent Registry.** Register any agent (Bedrock, Vertex, LangGraph, custom HTTP service, A2A agent, SaaS-embedded copilot) without moving or rewriting it; single place for discovery, access, ownership |
| Skills registry | No | **Yes — Skills Registry.** Versioned, reusable agent skills with scripts/documents/images as attached assets; created via UI or CLI, attachable to agents, managed declaratively via GitOps; context loaded only when needed |
| A2A protocol proxying | **Yes — `ai-a2a-proxy` (3.14).** JSON-RPC and REST bindings, agent-card URL rewriting to the gateway, transparent proxy | Yes — A2A normalization/universal adapter across frameworks |
| A2A authN/Z | Centralized authN/Z on all A2A traffic | Auth, authz, rate limiting, cost attribution per agent hop |
| A2A telemetry | Payloads, latency, token usage, errors; per-RPC audit trail with caller identity; Prometheus + OTel metrics and tracing | Per-request agent-workflow trace views |
| Session awareness | Protocol-level proxying | Session-aware (MCP/A2A), multi-step workflow handling, inter-agent message routing |

**Read:** Kong governs agent *traffic* well and does it on the same data path as everything else. TrueFoundry governs agent *inventory* — who owns which agent, what version, what skills it can use — which Kong simply does not offer. If your near-term problem is "we have 40 agents and nobody knows who owns them," Kong doesn't answer it.

### 4.7 Authentication and security

| Capability | **Kong** | **TrueFoundry** |
|---|---|---|
| Client auth to the gateway | Full Kong catalog: key-auth, JWT, OAuth2, OIDC, mTLS, HMAC, LDAP, ACLs, consumer groups | API keys, scoped **virtual keys**, OAuth 2.0, SSO/OIDC |
| Admin/platform RBAC | Kong Manager / Konnect RBAC, teams, workspaces | RBAC with teams, per-team isolation |
| SSO | Yes (enterprise) | Yes |
| Provider credential handling | Secret management backends: HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, env | Centralized provider credentials; developers never hold raw keys |
| Per-team virtual keys | Achievable via consumers + credentials | Native — scoped API keys per team/app mapped to provider creds |
| Audit logs | Yes (enterprise) | Yes |
| mTLS / network security | Mature — mTLS, TLS termination, IP restriction, WAF-adjacent plugins | Standard; network posture inherited from your K8s |
| Compliance builds | FIPS-compliant builds available | Air-gapped deployment architecture |
| MCP/tool authorization | OAuth2 for MCP endpoints | OAuth 2LO/3LO + **per-tool RBAC** |

**Read:** For north-south API security, Kong is decisively deeper — this is a decade-plus of enterprise gateway work and you already own it. TrueFoundry's edge is AI-shaped identity: virtual keys and tool-level authorization designed around teams, apps, and agents rather than API consumers. Kong can approximate the virtual-key pattern with consumers; it cannot currently approximate per-tool MCP authorization.

### 4.8 Observability and tracing

| Capability | **Kong** | **TrueFoundry** |
|---|---|---|
| Metrics | Prometheus (token counts, provider latency), OTel metrics | Token usage, latency, error rates, request rates |
| **GenAI tracing** | **OTel GenAI span attributes (3.13+)** — inputs, model, outputs, usage, tool/agent interactions | OpenTelemetry-compliant tracing |
| Latency detail | Provider latency, historical comparison | P50/P90/P99 **plus time-to-first-token** |
| Request/response payload inspection | Via log plugins (HTTP Log, Datadog, Splunk) into your stack, or Konnect analytics | **Built-in** log storage (ClickHouse) with an inspection UI |
| Agent workflow debugging | A2A/MCP traces via OTel | Per-request debugging views for agent workflows |
| Prebuilt dashboards | **Konnect** AI analytics, traffic maps, error/latency trends | In-product dashboards regardless of deployment mode |
| Third-party integrations | Dynatrace AI observability, Datadog, Splunk, Grafana, any OTel backend | Langfuse integration; OTel export |
| Self-hosted parity | Telemetry yes; **dashboards need Konnect or DIY** | Full parity |

**Read:** Kong's *instrumentation* is genuinely strong — GenAI OTel semantic attributes plus MCP and A2A spans is more than most gateways emit. What Kong doesn't ship outside Konnect is the LLM-observability *product*. If you already run Datadog/Grafana/Dynatrace, that's a feature, not a gap. If you don't, TrueFoundry saves you a build.

### 4.9 Prompt, model, and platform lifecycle

| Capability | **Kong** | **TrueFoundry** |
|---|---|---|
| Prompt templating | `ai-prompt-template`, `ai-prompt-decorator` | Prompt management with versioning |
| Prompt playground | No | **Yes** |
| Prompt versioning/registry | No | **Yes** |
| Prompt compression | **`ai-prompt-compressor`** — shrink prompts to cut cost/latency | Not documented |
| Semantic cache | Yes (`ai-semantic-cache`, enterprise) | Yes — exact-match and semantic, configurable expiry/invalidation |
| RAG | **`ai-rag-injector`** — automated vector DB lookup and context injection | Not a gateway primitive |
| Request/response transformation by LLM | `ai-request-transformer`, `ai-response-transformer` | Not documented |
| Model hosting / fine-tuning | **No** — governs traffic to self-hosted models, doesn't run them | **Yes** — model deployment, serving, fine-tuning, GPU orchestration on your K8s |
| Agent build/run platform | No | Yes — agent platform alongside the gateway |

**Read:** Kong's prompt features are *traffic-shaping* (compress it, decorate it, inject RAG context) — clever, unusual, and directly cost-saving. TrueFoundry's are *lifecycle* (author it, version it, test it). They barely overlap. And the model-hosting column is the single biggest scope difference between the two products.

### 4.10 Scorecard

Ratings are relative between these two products only.

| Area | Kong | TrueFoundry | Edge |
|---|---|---|---|
| LLM routing & load balancing | ●●●●○ | ●●●●○ | Even (Kong on algorithms, TF on ergonomics) |
| Complexity-aware routing | ●●●●○ | ●●○○○ | **Kong** (via NeMo Switchyard) |
| Failover & retries | ●●●●○ | ●●●●○ | Even |
| Cost control & budgets | ●●●●● | ●●●●○ | **Kong** (enforcement) / **TF** (self-hosted reporting) |
| Guardrails | ●●●●● | ●●●●○ | **Kong** breadth; **TF** for tool-call guardrails |
| MCP traffic gateway | ●●●●○ | ●●●●○ | Even (Kong wins API→MCP) |
| MCP registry | ●●○○○ | ●●●●● | **TrueFoundry** |
| Agent registry / skills | ●○○○○ | ●●●●● | **TrueFoundry** |
| A2A traffic governance | ●●●●○ | ●●●○○ | **Kong** |
| Auth & security | ●●●●● | ●●●○○ | **Kong** |
| Observability & tracing | ●●●●○ | ●●●●○ | Kong instrumentation; TF out-of-box product |
| Prompt lifecycle | ●●○○○ | ●●●●● | **TrueFoundry** |
| Model hosting | ○○○○○ | ●●●●● | **TrueFoundry** |
| Self-hosted feature parity | ●●●○○ | ●●●●● | **TrueFoundry** |
| Operational fit *for us today* | ●●●●● | ●●○○○ | **Kong** |
| Vendor durability | ●●●●● | ●●●○○ | **Kong** |

---

## 5. What Changes Because We Already Run Kong Operator + Kong Gateway

### 5.1 The Kong path: what it actually costs us

**Effort is low, and that is the headline.**

- **No new data plane.** AI plugins ship inside the Kong Gateway binary. Enabling `ai-proxy-advanced` on a Route is the same `KongPlugin` CRD workflow as enabling rate limiting today — same repo, same PR review, same decK diff, same rollout.
- **No new control plane, no new on-call surface, no new failure mode** your team hasn't already debugged.
- **Existing primitives carry over directly:** consumers become LLM tenants; consumer groups become cost tiers; Vault/AWS Secrets Manager integration holds provider API keys; existing OIDC and mTLS terminate AI traffic unchanged; audit logs already flow where they need to.

**Four things to check before committing:**

1. **Licensing.** Most of the AI features you'd actually want are **Enterprise-only**: `ai-proxy-advanced`, `ai-semantic-cache`, `ai-rate-limiting-advanced`, `ai-semantic-prompt-guard`, `ai-pii-sanitizer`, `ai-mcp-proxy`, `ai-llm-as-judge`. Free/OSS covers basic `ai-proxy` single-target routing and prompt manipulation only. If our estate is OSS Kong today, "just turn it on" is actually a commercial conversation. If we're already on Kong Enterprise or Konnect, confirm the AI entitlement is in scope — Konnect **Plus** caps AI Gateway at **5 unique LLM models**; Enterprise is unlimited-but-custom-priced.
2. **Version floor.** MCP audit logs and metrics need **3.12+**, GenAI OTel spans need **3.13+**, A2A proxy needs **3.14**. Confirm our current data plane version and plan the Operator-driven upgrade — an unglamorous but real prerequisite.
3. **Konnect or not.** If we're self-managed and intend to stay that way, we get every plugin but none of the Konnect AI analytics, LLM cost database, or MCP Registry (§3). Decide now whether we're building that reporting layer ourselves or adopting Konnect.
4. **Blast radius.** LLM traffic has a different profile from our REST traffic: long-lived streaming connections, multi-second upstream latency, bursty token-heavy payloads, and plugins that make outbound calls to guardrail and embedding services. **Run AI traffic on a dedicated data plane pool** rather than the shared production proxies. Kong Operator makes this straightforward — a separate `GatewayConfiguration` and DataPlane deployment — and it isolates the tail-latency and connection-pool behavior of AI workloads from the API estate.

**What Kong will not give us,** no matter how well we configure it: an agent registry, a skills registry, prompt versioning or a playground, and a production-grade MCP registry with per-tool RBAC (that one is preview-only and Konnect-only).

### 5.2 The coexistence pattern (recommended if TrueFoundry wins on registries)

Do not think of this as Kong *or* TrueFoundry. The layered arrangement is the realistic outcome:

```
Clients / Agents
      │
      ▼
┌─────────────────────────────────────────────┐
│ Kong Gateway (existing, via Kong Operator)  │
│  • north-south edge: TLS/mTLS, OIDC, WAF    │
│  • existing REST/gRPC API estate            │
│  • ai-mcp-proxy: existing APIs → MCP tools  │
│  • coarse rate limiting, audit, routing     │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│ TrueFoundry gateway plane (in our VPC)      │
│  • LLM routing, fallback, semantic cache    │
│  • token/cost budgets, per-team virtual keys│
│  • MCP registry + tool-level RBAC           │
│  • agent + skills registry, prompt versions │
│  • LLM observability (ClickHouse)           │
└──────────────────┬──────────────────────────┘
                   ▼
     LLM providers · MCP servers · agents
```

- **Cost:** two control planes and two config surfaces to keep coherent; one extra network hop (~3–5 ms, immaterial next to LLM latency); a second vendor relationship and renewal.
- **Benefit:** we keep the Kong investment and edge posture intact while getting the AI-native registries now instead of waiting on Kong's roadmap.
- **Discipline required:** write down which layer owns which policy. Two systems that can both rate-limit will eventually both rate-limit, and debugging that at 2am is miserable. Suggested split — Kong owns identity, edge security, and the API estate; TrueFoundry owns model/token/cost policy and AI asset inventory.

### 5.3 What we would *not* do

Replace Kong with TrueFoundry. TrueFoundry is not a general-purpose API gateway — it has no comparable story for our existing REST/gRPC estate, edge security plugins, or the Gateway API/Operator workflow we've standardized on. Ripping out a working Kong estate to consolidate on a Series A AI platform is risk without a matching payoff.

---

## 6. Risks and Open Concerns

### Kong

- **MCP Registry is a tech preview** on Konnect only — no production SLA, API surface may change, and unavailable if we stay fully self-managed.
- **No agent or skills registry** on the roadmap we can see. If agent inventory governance becomes a 2026 requirement, Kong doesn't answer it.
- **No prompt lifecycle tooling** — prompt versioning and evaluation will live in another tool regardless.
- **Complexity routing depends on NVIDIA NeMo Switchyard**, an external decision service: another component to deploy, secure, and keep available in the request path.
- **The best cost and usage analytics are Konnect-tied**, which conflicts with a self-hosted-everything mandate.
- **Custom AI logic means Lua.** Extending Kong's AI behavior beyond the plugin catalog draws on a narrower talent pool than a Go/Python/TypeScript codebase.
- **Konnect pricing scales with API requests** ($200 per additional 1M on Plus) plus per-model AI limits — model our projected LLM volume before signing.

### TrueFoundry

- **Vendor maturity.** Series A, ~$21M raised, ~5 years old. Run real diligence: financials, support SLA, source escrow, and a documented exit path if the company is acquired or pivots.
- **Second control plane to operate.** Postgres, NATS, ClickHouse, blob storage, and gateway pods become our problem in a self-hosted deployment — a non-trivial addition to the platform team's surface area.
- **Overlapping scope.** We'd be buying an ML platform, agent platform, and prompt manager alongside the gateway. Confirm we can adopt the gateway alone without being pushed toward the full platform.
- **Smaller install base** means fewer peers to compare notes with, fewer StackOverflow answers, and less battle-testing at extreme scale than Kong.
- **Vendor-published benchmarks and comparisons.** The 3–4 ms / 350 RPS-per-vCPU figures, the 99.99% claim, and the Kong-vs-TrueFoundry blog series are all TrueFoundry's own. Reproduce the latency numbers on our hardware with our guardrails enabled before quoting them internally.
- **Architecture ambiguity** between the documented Hono-based gateway pods and marketing references to a Rust data plane — clarify which component runs which, since it affects performance expectations.
- **Not an API gateway.** It cannot absorb the rest of our estate, so it is additive cost, not consolidation.

---

## 7. Decision Framework

| If this is our top priority… | Choose |
|---|---|
| Minimize new operational surface and time-to-value | **Kong** |
| Consolidate LLM, MCP, A2A, and API traffic on one data path | **Kong** |
| Hard dollar budget caps per team/tier, enforced at the proxy | **Kong** (Konnect for the reporting) |
| Broadest guardrail catalog with cloud safety-service integrations | **Kong** |
| Expose our existing internal APIs to agents as MCP tools | **Kong** (`ai-mcp-proxy`) |
| Route by prompt complexity to cheap vs. frontier models | **Kong** (+ NeMo Switchyard) |
| Lowest vendor risk / easiest procurement | **Kong** |
| Production MCP registry with per-tool RBAC and approval workflows | **TrueFoundry** |
| An inventory of who owns which agent, and reusable agent skills | **TrueFoundry** |
| Full feature parity in a self-hosted or air-gapped deployment | **TrueFoundry** |
| Prompt versioning, playground, and evaluation in the same tool | **TrueFoundry** |
| Also need to host and serve open-weight models on our GPUs | **TrueFoundry** |
| Guardrails applied to agent *tool calls*, not just prompts | **TrueFoundry** |
| LLM observability UI without building it on Datadog/Grafana | **TrueFoundry** |

---

## 8. POC Verification Checklist

Nothing above substitutes for testing. Run both in parallel for two weeks against real traffic.

**Verify with Kong**
1. Current data plane version, and the Operator upgrade path to 3.14.
2. Exact license entitlement for `ai-proxy-advanced`, `ai-rate-limiting-advanced`, `ai-semantic-cache`, `ai-pii-sanitizer`, `ai-semantic-prompt-guard`, `ai-mcp-proxy`, `ai-a2a-proxy`.
3. Cost-based rate limiting end to end: configure per-model `input_cost`/`output_cost`, set a consumer budget, confirm the 429 and the accounting accuracy against provider invoices.
4. Added p99 latency with PII sanitizer + semantic prompt guard + semantic cache all enabled — the guardrail chain is where the latency goes.
5. Semantic routing and cache behavior, including which vector store/embedding provider is required and who operates it.
6. Whether MCP Registry tech preview can be trialed, and what Kong will commit to for GA timing.
7. Whether the reporting we need is achievable on Prometheus + OTel without Konnect — build one real dashboard, don't assume.
8. Streaming/SSE behavior and connection handling on a dedicated DP pool under load.

**Verify with TrueFoundry**
1. Reproduce the ~3–4 ms / 350 RPS-per-vCPU numbers on our hardware **with guardrails enabled** and realistic payload sizes.
2. Full self-hosted install on our K8s: real effort for Postgres, NATS, ClickHouse, blob storage — and who owns backup/restore and upgrades.
3. Confirm exactly what egresses in a self-hosted deployment (docs say login emails + request-volume metrics) and whether it can be fully disabled for air-gapped operation.
4. Agent Registry and Skills Registry against our actual agents — not a demo agent.
5. MCP tool-level RBAC with our IdP: 3LO flow, group mapping, and audit output.
6. Whether cost/quality-aware complexity routing is a shipped gateway feature or a blog post.
7. ClickHouse retention, storage growth, and cost at our projected request volume — this is the sleeper operating cost.
8. Contract terms: source escrow, support SLA, data processing, and exit/export of registry contents.

**Verify for both**
- Failover behavior during a real provider outage (kill the primary, measure recovery and error budget).
- Accuracy of token/cost accounting versus actual provider bills over a full billing cycle.
- Guardrail false-positive rate on our real prompts — the number that determines whether developers route around the gateway.
- Config drift and rollback story under GitOps.

---

## 9. Sources

**Kong**
- [Kong AI Gateway docs](https://developer.konghq.com/ai-gateway/)
- [Kong AI Gateway product page](https://konghq.com/products/kong-ai-gateway)
- [Kong MCP Traffic Gateway docs](https://developer.konghq.com/mcp/)
- [Kong MCP Registry announcement (Feb 2026)](https://konghq.com/company/press-room/press-release/kong-introduces-mcp-registry)
- [Kong MCP Registry tech preview](https://konghq.com/blog/product-releases/kong-mcp-registry-tech-preview)
- [Kong AI Gateway 3.14 release](https://konghq.com/blog/product-releases/kong-ai-gateway-3-14)
- [AI A2A Proxy plugin](https://developer.konghq.com/plugins/ai-a2a-proxy/)
- [AI Rate Limiting Advanced plugin](https://developer.konghq.com/plugins/ai-rate-limiting-advanced/)
- [LLM cost optimization cookbook](https://developer.konghq.com/cookbooks/llm-cost-optimization/)
- [Gen AI OpenTelemetry span attributes](https://developer.konghq.com/ai-gateway/llm-open-telemetry/)
- [Intelligent model routing with NVIDIA NeMo Switchyard](https://konghq.com/blog/engineering/llm-routing-kong-ai-gateway-nvidia-nemo-switchyard)
- [Metering & billing cost analytics](https://developer.konghq.com/metering-and-billing/cost-analytics/)
- [Kong Operator docs](https://developer.konghq.com/operator/)
- [Kong pricing](https://konghq.com/pricing)
- [Kong Inc. — Wikipedia](https://en.wikipedia.org/wiki/Kong_Inc.)
- [Kong tops $100M ARR](https://konghq.com/company/press-room/press-release/100m-arr)

**TrueFoundry**
- [TrueFoundry AI Gateway product page](https://www.truefoundry.com/ai-gateway)
- [Introduction to AI Gateway (docs)](https://www.truefoundry.com/docs/ai-gateway/intro-to-llm-gateway)
- [Gateway plane architecture (docs)](https://www.truefoundry.com/docs/platform/gateway-plane-architecture)
- [Deploy control plane and compute plane (docs)](https://www.truefoundry.com/docs/deploy-control-and-compute-plane)
- [MCP Gateway overview (docs)](https://www.truefoundry.com/docs/ai-gateway/mcp/mcp-overview)
- [Agent Registry (docs)](https://www.truefoundry.com/docs/agent-platform/agent-governance/agent-registry)
- [Routing config / load balancing (docs)](https://www.truefoundry.com/docs/ai-gateway/load-balancing-overview)
- [Cost tracking (docs)](https://www.truefoundry.com/docs/ai-gateway/cost-tracking)
- [Skills Registry announcement](https://www.truefoundry.com/blog/introducing-skills-registry-reusable-agent-skills-for-production-ai-systems)
- [Agent Gateway announcement](https://www.truefoundry.com/blog/introducing-agent-gateway-a-unified-control-plane-for-enterprise-ai-agents)
- [Guardrails AI integration](https://www.truefoundry.com/blog/guardrails-ai-truefoundry-ai-gateway)
- [NVIDIA NeMo Guardrails integration](https://www.truefoundry.com/blog/nvidia-nemo-guardrails-truefoundry-ai-gateway)
- [Gateway performance blog](https://www.truefoundry.com/blog/truefoundry-llm-gateway-is-blazing-fast)
- [TrueFoundry pricing](https://www.truefoundry.com/pricing)
- [$19M Series A — Intel Capital](https://www.intelcapital.com/truefoundry-secures-19-million-series-a-funding-to-transform-ai-deployment-at-scale-powered-by-their-agent-on-autopilot/)
