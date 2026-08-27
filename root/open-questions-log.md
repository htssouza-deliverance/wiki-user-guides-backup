<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 063c2ffd-24eb-4079-83ff-449a730eb0a5
Slug: open-questions-log-platform-documentation
Status: PUBLISHED
Version: 3 (2026-07-05T12:25:41.814Z) by Alex Smith
Backed up: BASE-470
-->

# Open Questions Log — Platform Documentation

*Living document. Started 2026-07-03 from the chat/search walkthrough; extended 2026-07-03 after the H2 Kickoff + Competitive Intelligence deck gap analysis; extended 2026-07-05 from the User Guides completion/audit pass. Supersedes the SharePoint copy ("Platform_Doc_Open_Questions_Log_2026-07-03") as the working version.*

Questions for tech/engineering validation. Each one blocks either a wiki correction or a customer-facing claim. When a question is answered, record the answer inline and apply the resulting wiki edit.

## From the June walkthrough (items 1–4)

**1. Model picker vs. SmartRouter precedence.** A manual model picker exists in new-chat (walkthrough-confirmed) and the Smart Router wiki page says the router always decides. Which wins? Does selecting a model pin it, or set a preference the router can override? Affects the Smart Router page and any "fully automatic routing" claim. Related: OSA-308.

**2. Agent search — full or partial?** Walkthrough showed searching agents by name/role/capability working, but OSA-391 (search, tags & favourites) is still Backlog. Is basic search live with OSA-391 adding tags/favourites on top, or was the walkthrough showing a filtered list?

**3. Skills feature — full scope.** Original walkthrough was cut short mid-description of a skill's detail view (company name, primary domain, primary competitor fields). Largely answered by appinfo §2.4 (typed input form → prompt template → rendered branded output; matches the account-research pattern), but the full current field set and skill list still need code confirmation.

**4. Agent template count.** Confirm the complete current list is exactly: RFP Response Agent, Default Judge, Document Exporter. Related: OSA-259, 289, 334, 354.

## From the deck gap analysis (items 5–12, added 2026-07-03)

**5. Built-in skills count: 20 or 25?** appinfo (v1.2.0) documents 20 built-in skills; the H2 Kickoff deck claims "25 skills live." Count the skills that ship in the skills package on `development`. Whichever is right, Docs 03/07 and the deck should agree.

**6. What is the "6-layer OS"?** H2 deck Engineering KR: "6-layer OS at 99.9% uptime." The wiki defines governance layers L1–L4 only. What are the six layers? This term will leak into external material if undefined.

**7. Substantiation for "~75% cost reduction (production)".** The competitive deck states this as a measured customer result. The mechanism (cost-saved-vs-premium logging per routing decision) is real — but is there an actual customer deployment measurement behind 75%? If yes, capture the source; if no, the deck should say "up to" with a modelled basis or drop the number.

**8. Substantiation for "SLM routing: 30%+ cost reduction".** Engineering KR presented as in-flight. Is SLM-specific routing (as distinct from existing cost-aware pool routing) actually built or scheduled? What's the basis of the 30% figure?

**9. NVIDIA OpenShell status.** OSA-66 is Backlog/LOW, yet the competitive deck builds a full competitor-comparison table around it as a present offering. What is OpenShell concretely (scope, timeline), and what can honestly be claimed today (DGX/HPE deployment support is real)?

**10. MCP library governance features.** The competitive deck claims, at wire level: data-classification propagation, PII masking before LLM context, agent-level connector allowlists, credential-vault integration. None appear in appinfo, the wiki, or tickets. Which of these four exist in code today, which are planned, which are aspiration?

**11. Developer portal / SDK / CLI existence.** The competitive deck's comparison implies Deliverance ships an SDK with governance-tier skill manifests and cross-platform skill portability. Documented reality is OpenAPI 3.1 + Swagger UI. Does any SDK/CLI/portal exist or have a ticket? What's honestly claimable?

**12. Deployment time story: 4 weeks or 6?** Competitive deck: "4 wks from contract to live production workflow." One-pager + H2 deck: "as little as 6 weeks," with tier-dependent FDE deployments of 4/6/8 weeks. Agree one canonical formulation (e.g. "first governed use cases live in as little as 4–6 weeks depending on tier") and align all collateral.

## From the User Guides completion/audit pass (items 13–15, added 2026-07-05)

**13. Security Model page contradicts single-tenant reality — HIGH priority.** The "Security Model" wiki page (connector v2, ADR-0007 companion) still describes the platform as **multi-tenant with per-row Postgres RLS and a `deliverance_tenant_id` isolation filter** — e.g. "a user in tenant A can never see chunks from tenant B," RLS requires `app.current_tenant_id`, `tenant_isolation_*` policies default-deny. appinfo §5 and §9 state the opposite: the platform was collapsed to **single-tenant**, app queries carry no tenant filter, and `deliverance_tenant_id` remains as a vestigial column that nothing filters on. So the page documents an isolation model that no longer exists. This blocks: (a) any security-reviewer-facing use of that page, and (b) accurate reconciliation of ADR-0007. **Needs the security lead / connectors owner to confirm the current isolation model and rewrite the page (and ADR-0007) accordingly.** Note: the customer-facing user guides (E6, E7) already describe isolation correctly at capability level ("single-tenant, isolated, data never leaves the deployment"), so this is an internal-doc correction, not a customer-facing gap. Until resolved, do not cite the Security Model page's tenant-isolation section, and keep the RLS-removal history internal per appinfo §10.

**14. MCP — exact set of exposed tools and client setup.** A "Programmatic access & MCP integration" section was added to E6 (2026-07-05) to close the one feature-coverage gap vs. appinfo §8 (MCP tools were previously unrepresented across E1–E9). appinfo §8/§3/§4 confirm the platform exposes search/agents/connectors as MCP tools via a dedicated server. Still to confirm before any *named* customer integration claim: (a) the precise set of capabilities exposed over MCP today, (b) whether exposure is admin-configurable per deployment and how, (c) any client-specific setup needed for a given MCP-aware client to connect end-to-end. E6 currently carries this as `[Confirm]`; keep it there until engineering answers.

**15. Doc-status metadata drift (process learning, corrective action applied).** During the audit, every page in the User Guides series (T1–T2, H1–H6, E1–E9, R1–R4) was found to be fully written and Published, but the series index table listed roughly half of them as "Draft" — stale metadata that would lead Sales to skip finished material. The index Status column was corrected on 2026-07-05 (rev 8). Open question for the docs owner: **what is the source of truth for a page's status, and how do we keep the index table in sync with each page's actual publication state** so this drift doesn't recur (e.g. generate the table from page status rather than maintaining it by hand)?

## Resolved

*(move items here with their answers as they're confirmed)*

---

*Related: SharePoint working docs in DeliveranceAI-GTM / 00 Source of Truth / 02 Product; Doc 07 — Roadmap (which enforces the current-vs-planned boundary these questions police).*
