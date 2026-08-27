<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 22cff72b-3e60-4297-acd9-2e37a26c384b
Slug: 04-models-smart-routing
Status: PUBLISHED
Version: 4 (2026-07-03T16:56:47.270Z) by Alex Smith
Backed up: BASE-470
-->

## Bring your own models

The platform ships no model of its own. Admins register **providers** — Anthropic, OpenAI (and any OpenAI-compatible endpoint), Azure OpenAI, AWS Bedrock, Google Gemini and Vertex, Mistral, Cohere, HuggingFace TEI, Ollama (self-hosted) — with API keys encrypted at rest. The platform pulls each provider's live model list, and admins set deployment-wide defaults for each job a model does: chat, embeddings, reranking, the guardrail judge, and the eval judge. Individual models can be toggled on and off.

This is the practical meaning of "model-agnostic": a customer already committed to Bedrock keeps using Bedrock; a sovereign deployment runs everything against local vLLM models; a cost-sensitive customer mixes a cheap model for easy queries with a premium one for hard ones — and can change their mind later without replatforming.

## SmartRouter: the decision behind every request

Every chat message, agent step, and AI-search answer passes through the router before any model is called. The router's job: send each request to the best-value model that can actually handle it.

**Pools, not models.** Models are grouped into named pools — by default *fast*, *standard*, *premium* — each with a cost per 1,000 tokens, an operator-set quality score, and an **ordered failover chain** of member models (priority 1 first).

**Complexity scoring first.** Before any strategy runs, the router scores the request 0→1 for complexity using six signals: length, density of reasoning words ("why", "compare", "evaluate"), logical connectors ("however", "therefore"), sentence count, negation density, and presence of code. It also detects the task type (code, reasoning, summarise, factual Q&A, creative, data analysis...). Very short queries are capped low so "hi" never routes to a premium model.

**Then a strategy picks the pool.** Six are available, admin-configurable with a live preview:

- **Rule-based** (default): priority-ordered rules — match on token count, complexity, task type, keywords, regex, time-of-day windows, or user group; first match wins. Rules can combine with AND/OR.
- **Cost-aware**: picks the *cheapest pool that clears a quality floor* — and for high-complexity requests the floor automatically rises, so hard problems never land on weak models to save pennies. Every decision records the cost saved versus always using premium: the raw material for ROI reporting.
- **Semantic**: matches the query's meaning against operator-provided example queries per pool.
- **LLM classifier**: a model classifies the request (higher accuracy, added latency — best standalone).
- **Capability**: maps task types straight to pools, upgrading very complex requests.
- **Hybrid**: a weighted blend of rule/semantic/cost scores; degrades gracefully if one engine is unavailable.

## When things fail: three layers deep

1. **Within a pool**: if the first-choice model is down or disabled, the router walks the pool's chain to the next member. A per-model **circuit breaker** (tracking failure rate and latency) temporarily takes flaky models out of rotation, with a cooldown before retry.
2. **Across pools**: if an entire pool is exhausted, requests fall to a designated fallback pool, then an emergency fallback.
3. **Degraded mode**: if too many breakers are open platform-wide, the router stops strategising and switches to a configured survival behaviour — reuse the last model that worked, serve from the semantic cache only, or return an honest error.

An **SLO monitor** can auto-downgrade a pool that's breaching latency targets, and **spend guards** enforce cost caps per user, group, pool, or deployment-wide — configurable to hard-block, fall back to the cheapest capable model, or warn (Doc 05 covers the FinOps reporting side).

There's also a **semantic response cache**: with caching enabled, a request nearly identical to a recent one (similarity ≥ 0.95 by default) is answered from cache with no model call at all.

## Everything is observable

Every routing decision (when logging is on) is recorded: complexity score, detected task type, strategy used, chosen pool/model/provider, estimated cost, cost saved vs premium, whether a fallback fired and why, and the routing overhead itself. A webhook fires on every fallback for alerting. Admins get a **Live Routing Preview** — test any query against current config and see the full decision, including the hybrid score breakdown, without sending real traffic — plus routing analytics and thumbs-up/down feedback on routing decisions, persisted to the database **[Post-1.2: OSA-167]**.

## Open question (do not resolve in customer material yet)

Users can manually pick a model in new chat, and agents lock the picker to their configured model **[Post-1.2: OSA-308]** — but the documented precedence between a user's manual pick and the router's decision is unconfirmed (Open Questions Log #1). Until answered, describe the platform as "automatic routing with user/agent override available by permission" and avoid absolute phrasing in either direction. **[Confirm]**

---

*Sources: appinfo §2.7, §2.13, §7 (v1.2.0); Smart Router wiki page; OSA-167, 204, 234, 264, 266, 290, 308; v1.6.0 release notes.*
