<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 0dd15f90-773d-402e-9fff-75d5bb564e01
Slug: untitled-2
Status: PUBLISHED
Version: 15 (2026-07-29T09:56:58.256Z) by Jess Waving
Backed up: BASE-470
-->

# Adding a licence-gated feature

> The end-to-end procedure for putting a new capability behind a licence
> entitlement: declaring the slug, enforcing it on the backend, hiding it on the
> frontend, the tests that will fail, and the issuance-side change in the
> separate `licensing` repo.

## Read this before you touch a tier template

Editing a tier's `tierFeatures` in the licensing repo is <strong>a live entitlement
change to every existing customer on that tier</strong>, not a form default. The
reconciler full-syncs `licence_features` for every non-revoked licence on that
tier — features **added and removed** — and online deployments pick it up on
their next heartbeat.

Adding your slug to Foundation retroactively grants it to every Foundation
customer. Removing one revokes it. Plan the change accordingly, and see
[Step 6](#step-6--issue-the-slug-licensing-repo).

> `licensing/docs/tier-catalogue.md` currently says the opposite ("already-issued
> licences are never touched"), as does the `spec.ts` "pre-fills" comment. Both
> are wrong — `apps/api/src/catalogue/apply.ts` is authoritative and its
> docstring describes the full-sync. Trust the code.

## Never gate a universal capability

Safety, governance and audit are properties of the platform, not upsells. The
nine **universal capability slugs** (`chat_hybrid_search`,
`knowledge_connectors`, `skills_document_generation`, `byo_models`,
`llm_routing_finops`, `prebuilt_agents`, `guardrails_audit_killswitch`,
`compliance_pack`, `identity_sso_rbac`) ride on every tier and are purely
descriptive — they state what a Foundation licence includes. <strong>The platform must
never gate on them.</strong>

A test enforces the principle for the obvious offenders: `governance`,
`analytics` and `frontendTelemetry` must never resolve to a slug
(`shared/types/src/licence-entitlements.test.ts`). If your capability is a
safety or compliance control, stop — it isn't a licensed feature.

## Step 0 — Choose the gate shape

|  | **Flag-mode** | **Endpoint-mode** |
| --- | --- | --- |
| Use when | The whole capability is fronted by an operator feature flag | There's no operator flag, or only *some* endpoints are gated |
| Registry | `LICENCE_GATED_FLAGS` | `ENDPOINT_GATED_SLUGS` |
| Backend call | `isCapabilityEnabled(sql, 'flag')` | `requireEntitlement(sql, 'slug')` |
| Effective enablement | operator flag **AND** entitlement | entitlement only |
| Settings toggle | Auto-hidden without the slug | n/a |
| Examples | `rfpWorkflow`, `actions`, `evals`, `externalInvoke` | `agent_builder`, `multi_agent_orchestration` |

Endpoint-mode exists for capabilities where a flag would be too coarse.
`agent_builder` is the canonical case: the `agentBuilder` operator flag also
fronts the *universal* pre-built-agent surface (list / run / approvals), so the
flag stays licence-independent and the slug gates authoring
(create/clone/edit/delete) per endpoint instead.

A flag may map to more than one capability, and two flags may share a slug —
`externalInvoke` and `openaiCompatibleEndpoint` both map to `llm_gateway`.

## Step 1 — Declare it in the registry

`shared/types/src/licence-entitlements.ts` is the single source of truth, shared
by client-api, model-router, api-gateway **and** the browser bundle. Flag-mode:

```ts
export const LICENCE_GATED_FLAGS = {
  rfpWorkflow: 'rfp_responder',
  // …
  myCapability: 'my_new_slug',
} as const;
```

Endpoint-mode: export a constant and add it to `ENDPOINT_GATED_SLUGS`.

Import from the package (`@deliverance/types`), never the file path. Note that
`licence-state` and `licence-validator` deliberately do *not* import the
registry — they take a `slug: string` so they stay leaf packages.

> **Use the exported constant at call sites.** Two existing sites pass the
> literal `'multi_agent_orchestration'` instead of
> `MULTI_AGENT_ORCHESTRATION_ENTITLEMENT` (`packages/client-api/src/routes/agents.ts`).
> That works, but it means a grep for the constant misses real enforcement.
> Don't add more.

## Step 2 — Enforce it on the backend

**Flag-mode.** `isCapabilityEnabled(sql, flag)` in
`packages/client-api/src/lib/features.ts` *is* the AND — it reads the operator
flag first (no licence read if the flag is off) then the entitlement. Add a
derived wrapper next to `isRfpWorkflowEnabled` / `isActionsEnabled` and call it
from every trigger path.

Mind the two strictness semantics: opt-in flags require a literal `true`;
pass `{ failOpen: true }` only for default-on flags, where "not `false`" is
enough.

**Endpoint-mode.** In the route handler:

```ts
const entitled = await requireEntitlement(opts.sql, 'my_new_slug');
if (!entitled.allowed) return reply.status(403).send({ error: entitled.reason });
```

**Request-scoped alternative.** Where the plugin already registers
`createAttachLicenceInfo(sql)` as a preHandler, use
`requireFeature(req, 'my_new_slug')` instead — same 403, no extra DB read. That
preHandler is *decorate-only*: it never blocks, because global enforcement
belongs to the api-gateway middleware.

Three rules for the gate itself:

- **403, not 451.** 451 is the gateway's global lock; per-feature denial is 403
with `{ error: <reason> }`.
- **Check existence before entitlement.** Order the 404 before the 403 (as
`agents.ts` does) so an unauthorised user can't probe which resources exist by
reading the licensing error.
- **Gate the execution boundary, not just CRUD.** `actions_write_back` gates the
definition CRUD *and* `executeActionTool`, because every run surface (chat,
agent runs, workers, replays, skills) funnels through the latter. A gate on
the authoring route alone leaves the capability reachable.

## Step 3 — The settings write-gate is automatic

`PATCH /client/v1/settings/features` loops the registry and refuses to enable a
gated flag without its slug — you get this free from Step 1, no code needed.

Two deliberate asymmetries to know: it only runs when a licence is **activated**
(so unlicensed dev boxes can still toggle), and it only checks flags being set
to `true` (turning a capability *off* is never licence-checked).

## Step 4 — Hide it on the frontend

Frontend gating is **hiding, not enforcement** — the backend gate is the real
one. Add, as applicable:

| Surface | What to add |
| --- | --- |
| Flag type | Key in `FeatureFlags` + a `DEFAULTS` entry (default **false**) in `packages/frontend/src/lib/features.ts` |
| Settings toggle | A `FEATURE_DEFINITIONS` row in `routes/settings.tsx` — `visibleDefinitions` hides it automatically, and a hidden flag is omitted from the save payload |
| Route | `beforeLoad: () => { if (!isCapabilityEnabled('myCapability')) throw redirect({ to: '/' }); }` in `router.tsx` — put it on the pathless layout route to cover every child |
| Sidebar | Item-level filter, or `requiredFeature: 'my_new_slug'` on the `NavSection` |
| Whole workspace | `requiredFeature` (slug) + `requiredFlag` (flag) in `lib/workspaces.ts` |
| In-page affordance | `authStore.hasFeature(SLUG)` to disable buttons rather than blank the page |

Two things that bite:

- **The two halves fail in opposite directions, by design.** The flag half fails
*closed* (falls back to `DEFAULTS`); the entitlement half fails *open* when no
licence is activated, so dev and setup deployments aren't bricked — but
*closed* if the licence fetch itself threw.
- **Licence info is fetched once per page load**, in `checkAuth`, whereas feature
flags re-fetch on every navigation. A licence change mid-session isn't picked
up until reload or an explicit `setLicenceInfo` (which the admin import and
trial-confirm paths do).

If the capability needs a master switch but shouldn't appear in Settings, clone
the unlisted-page pattern (`routes/rfp-toggle.tsx`) and register that page
**ungated** — gating a master switch on the flag it controls makes the feature
unrecoverable once off.

## Step 5 — Gating a service that isn't client-api

Take `Sql`, resolve directly, return a boolean, never throw — the model-router
pattern:

```ts
export async function isMyThingEntitled(sql: Sql, log?: Logger): Promise<boolean> {
  try {
    return isEntitled(await getLicenceState(sql), LICENCE_GATED_FLAGS.myCapability);
  } catch (err) {
    log?.warn?.({ err }, 'entitlement read failed; treating as disabled');
    return false;
  }
}
```

Two infrastructure consequences, both of which have broken builds before:

1. **The service needs `LICENCE_PUBLIC_KEY_PEM` in its own environment** —
Dockerfile `ARG`/`ENV`, compose, and the Helm ConfigMap. Without it an
activated install resolves *invalid* and the gate denies: fail-closed for
paying customers.
2. <strong>Adding `@deliverance/licence-state` may pull the private
`@deliverance-ai/licence-types` into a service that never had a GitHub
Packages dependency</strong>, so its Dockerfile `pnpm install` starts needing auth.
Mirror client-api: `COPY .npmrc`, `--mount=type=secret,id=github_token`, and
`secrets: - github_token` on the compose service. PR CI compiles TypeScript
but does **not** build images, so this only surfaces on the post-merge GHCR
build.

## Step 6 — Issue the slug (licensing repo)

The platform can only enforce a slug the licensing server issues. In
[`Deliverance-AI/licensing`](https://github.com/Deliverance-AI/licensing),
`apps/api/src/catalogue/catalogue.config.ts` is catalogue-as-code, applied right
after migrations on every deploy — **merging the file IS the catalogue change.**

1. Declare the feature under the `os-platform` product.
2. Add it to the tierFeatures template for each tier that should include it
3. Dry-run locally: `npm run catalogue:apply:dry -w @deliverance-ai/api`.

Rules the reconciler enforces:

- **Slug is identity — never rename one.** A rename reads as "archive the old
entry, create a new one".
- **Retire with `archived: true`, never by deleting.** An active DB row missing
from the file fails the deploy on purpose.
- Order matters — `sort_order` derives from array position.

That repo's conventions differ from os-platform: <strong>no ticket key in branch
names</strong>, no `main`/`develop` — `development` and `production` are environment
branches, and **merging is deploying**. Ship the licensing change *before* the
os-platform release that enforces the slug, or the platform will gate a
capability nobody's token grants.

## Step 7 — Air-gapped deployments

Entitlements reach offline installs **only** via token re-import — they can't
heartbeat. Any release that starts enforcing a new slug needs a release-note and
runbook line telling air-gapped operators to import a re-issued token first,
or the capability denies until they do.

## Tests

**The drift guard will fail, and that's the point.**
`shared/types/src/licence-entitlements.test.ts` asserts the sorted
`ENFORCED_ENTITLEMENT_SLUGS` against a hardcoded list, so any new slug fails
until you consciously add it. Update the list — don't loosen the assertion.

Then extend:

| File | What to add |
| --- | --- |
| `shared/types/src/licence-entitlements.test.ts` | The slug in the closed list + a mapping assertion |
| `packages/client-api/src/lib/features.test.ts` | AND-term case naming the exact slug |
| `packages/client-api/src/routes/settings.test.ts` | A row in the flag→slug `it.each` (403 + no write) |
| `packages/frontend/src/lib/features.test.ts` | Entitlement + capability cases |
| `packages/frontend/src/router.test.tsx` | The route in the redirect `it.each` |
| `packages/frontend/src/components/layout/Sidebar.test.tsx` | Nav-hiding case |

**Harness pattern** — entitlement gates read `licensing.*` *inside* handlers, so
every scripted-SQL stub needs a non-consuming `licensing.` → `[]` intercept
(fresh install = fail-open) plus `invalidateLicenceStateCache()` in
`beforeEach`. The shared `scriptedSql` has `queueLicensing()` for tests that
script licence rows.

> **Known gap:** the settings `it.each` list and the `ENFORCED_ENTITLEMENT_SLUGS`
> assertion are hardcoded, not derived from the registry, and nothing statically
> asserts that every enforced slug has a runtime call site. A slug can be
> declared and never actually enforced without any test failing — verify your
> gate by hand.

## Verification

With a licence that **lacks** the slug: the endpoint returns 403, the UI surface
is absent, and the settings toggle refuses to enable. With one that **grants**
it: both work. Locally, get a token for either shape by following
[Licensing a local install](../local-development/local-licence-setup.md) — the
entitlement layer fails *open* on a fresh unlicensed box, so <strong>an unlicensed dev
stack will not exercise your gate at all.</strong> You must import a real token to test
it.

## Related

- Code: shared/types/src/licence-entitlements.ts, packages/licence-state/,packages/client-api/src/lib/{licence,licence-quota,features}.ts,packages/model-router/src/invoke/licence-entitlement.ts
