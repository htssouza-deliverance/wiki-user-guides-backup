<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: b7a1135c-1b1e-49ad-81aa-dc882c27f1d3
Slug: 06-deployment-security-administration
Status: PUBLISHED
Version: 5 (2026-07-05T12:16:43.318Z) by Alex Smith
Backed up: BASE-470
-->

## Single-tenant, self-hosted, anywhere

Each deployment serves exactly one customer and runs in an environment they control: **AWS, Azure, GCP, HPE Private Cloud AI, on-prem Kubernetes, or NVIDIA DGX**. The customer's data — documents, conversations, embeddings, model API keys — never leaves their deployment. There is no Deliverance-hosted shared cloud sitting behind it.

This is what makes three sales conversations straightforward:

- **Sovereignty/regulated**: fully air-gapped deployment is supported, including offline licence activation by file import — the platform can run with no outbound connectivity at all.
- **"Where does our data go?"**: nowhere. Models can even be local (Ollama/vLLM) for zero external inference.
- **White-label**: one isolated install per end customer, in whoever's cloud account the partner chooses (Doc 01).

Operationally, deployments ship with production scaffolding: backup/restore procedures documented and tested across clouds, multi-region disaster recovery (active/passive), monitoring and alerting (CloudWatch/SNS on AWS **[Post-1.2]**, Prometheus metrics throughout), documented rollback, and load/stress-test validation — all verified through the production-readiness ticket lineage (OSA-102, 128, 178–186, 209–210, 219, 222, 229, 251, 269, 282, 369, Done).

## The security model, in plain terms

**One front door.** A single gateway is the only externally exposed service. It authenticates every request, applies rate limits (three tiers: deployment-wide, per-user, per-endpoint — most restrictive wins), sets security headers, and signs a short-lived internal token so backend services only trust traffic that came through the front door. Everything else — the orchestrator, retrieval, guardrails, agents, document processing — is internal-only.

**Identity & access.** Session-based login plus API tokens (with optional IP allowlists) for programmatic access; OAuth/SAML configurable. RBAC with five roles (super-admin → viewer) over fine-grained permissions ("who can chat," "who can select a model," "who can manage settings," "who can invoke agents"). The user directory can sync from the identity provider, and permission groups drive both feature access and — via the per-chunk ACLs (Doc 02) — what content each person's search and chat can see.

**Secrets.** Provider API keys, connector OAuth tokens, and action credentials are AES-256-GCM encrypted at rest.

**Licensing as enforcement.** Deployments activate against signed licences (RSA-4096, keys held in KMS) carrying feature entitlements — e.g. a licence without the RFP entitlement cannot enable the RFP Responder, verified end-to-end (OSA-381, Done). Licences support expiry with renewal heartbeats (hourly), hardware binding, trial tiers with hard cutoff **[Post-1.2, in testing]**, and air-gapped import. For sell-through, this is the commercial control plane: partners' end-customer deployments are individually licensed and entitled.

## Administration: one control plane

Admins manage the whole platform from the dashboard:

- **Branding**: deployment name, logo, accent colours — flowing through the UI *and* into generated document exports **[Post-1.2]** (the white-label surface).
- **Feature configuration**: platform capabilities (governance, actions, agent builder, analytics, RFP workflow, evals) toggle per deployment, so an install exposes exactly what was sold.
- **Models & routing**: provider registration, model defaults per job, pool/rule configuration with the Live Routing Preview (Doc 04).
- **Connectors**: add/enable/disable sources, monitor sync runs, manage org-level service-auth connections **[Post-1.2]**.
- **Governance**: guardrail policies, violation review, eval rubrics, compliance reports, alert rules (Doc 05).
- **FinOps**: budgets, spend caps, cost analytics (Doc 05).
- **Users & access**: users, roles, groups, invitations, API tokens.
- **Audit**: the consolidated audit/access/violation log viewer.
- **First-run security**: initial admin bootstrap is a pre-seeded super-admin with forced password change (OSA-274, Done) — no open "create the first admin" page in production.

Settings changes take effect quickly (the settings cache invalidates on save; ≤60s platform-wide), and in-app documentation surfaces (user guides for connecting data sources, HTML help cards for agents and skills) reduce the "call support to do anything" burden (OSA-162, OSA-306, Done).

## Programmatic access & MCP integration

The platform isn't only a web app — its own capabilities can be driven from outside it, which matters for prospects who want to embed enterprise AI into their existing tools rather than send people to yet another tab.

**A documented API.** Everything the UI does runs on a versioned HTTP API behind the same single gateway, same authentication, same rate limits and same permission checks described above — so programmatic callers are governed identically to human users, not through a privileged side door. API tokens (optionally IP-restricted) authenticate machine-to-machine callers.

**Model Context Protocol (MCP).** The platform can expose its core capabilities — enterprise search over connected knowledge, running agents, and reaching connected data sources — as **MCP tools**. MCP is an emerging open standard for letting AI clients call external tools in a uniform way; supporting it means the customer's own AI clients and developer tools (for example, an MCP-aware IDE assistant or a downstream agent framework) can use Deliverance's permission-trimmed search and governed agents as building blocks in *their* workflows. The important selling point: access through MCP inherits the same permission trimming, guardrails, and audit trail as access through the web app — it's a new front end onto the governed platform, not a bypass of it.

Practically, this answers a common technical-buyer question — *"can we plug this into our own stack / IDEs / agent tooling instead of only using your UI?"* — with yes, at capability level. Which capabilities are exposed, and to whom, is an admin/deployment decision; scope it per customer rather than promising a specific client integration works out of the box. **[Confirm the exact set of exposed tools and any client-specific setup with engineering before committing to a named integration.]**

## What to check before promising

- **SSO/SCIM maturity**: OAuth/SAML config exists; automatic user sync on SSO login is an open ticket (OSA-189, To Do) and SCIM is listed as a gap in Feature Comparison V4. Scope identity integration per customer. **[Confirm]**
- **Cloud parity**: AWS is the most exercised path (production deployments, backups, alarms); Azure customer scripting and GCP/Azure database IAM auth are in progress (OSA-177, OSA-370). Don't promise identical turnkey maturity on every cloud without checking current state.
- **MCP integration**: the capability to expose tools over MCP is real, but treat a *specific* third-party client working end-to-end as a per-deployment scoping question, not a shipped guarantee. **[Confirm]**

---

*Sources: appinfo §2.11, §3–5, §4 (API surface), §8 (MCP) (v1.2.0); OSA licensing/production-readiness/DevOps lineage as cited inline; v1.6.0 release notes; Feature Comparison V4. MCP section added 2026-07-05 following a feature-coverage audit against the appinfo reference.*
