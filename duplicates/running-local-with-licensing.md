<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: fe13ebfb-097e-4fb8-9c92-3e71da4ad96b
Slug: untitled
Status: PUBLISHED
Version: 11 (2026-07-29T13:46:05.901Z) by Karl King
Backed up: BASE-470
-->

# Licensing a local install (option 1 — Vite)

> How to bring the stack up on a Mac with `tools/local-dev.sh` option 1 and get a
> licence onto it. Since [OSA-1022](https://github.com/Deliverance-AI/os-platform/pull/1978)
> the gateway licence lock is **live** — an unlicensed local install boots
> healthily, lets you log in, and then returns `451` on everything else.

## The two values that matter

Everything on this page depends on these. Get them wrong and the symptoms are
confusing rather than obvious.

| Env var | Value for local dev | Consumed by | Missing → |
| --- | --- | --- | --- |
| `LICENCE_PUBLIC_KEY_PEM` | **1Password → Engineering vault → `LICENCE_PUBLIC_KEY_PEM - Development`** | `api-gateway`, `client-api`, **`model-router`** | Explicit `LICENCE_PUBLIC_KEY_PEM is not configured …` error, surfaced as `verification_failed`. An activated install resolves **invalid** and denies — never a silent pass |
| `LICENCE_SERVER_URL` | `https://api.dev.activate.deliverance.ai` | `client-api` only | Heartbeat disabled; admin page shows last-heartbeat as "Not configured". Import still works — this is the legitimate airgapped shape |

`LICENCE_PUBLIC_KEY_PEM` verifies the signature on licence tokens;
`LICENCE_SERVER_URL` is the licensing server used for heartbeats and
offline-renewal lookups.

### Where to get the values

In most cases you don't fetch these by hand — `tools/local-dev.sh` seeds both
automatically (see below). Get them yourself when the seeding didn't run, you're
driving `docker compose` directly, or you need to repair a bad `.env`.

- **`LICENCE_PUBLIC_KEY_PEM`** — 1Password, **Engineering** vault, item
**`LICENCE_PUBLIC_KEY_PEM - Development`**. This is the *public* half of the
KMS signing key, so it isn't a secret in the cryptographic sense, but it is
environment-specific: the **Development** item pairs with the dev licensing
server below. A production or staging key against the dev server produces
`verification_failed` on import, which reads like a corrupt token rather than a
config mismatch. It is also the same value stored as a GitHub Actions variable
on the `development` environment — 1Password is just the copy you can reach
without repo admin.
- **`LICENCE_SERVER_URL`** — `https://api.dev.activate.deliverance.ai`

Dropped into `deploy/docker-compose/.env`:

```bash
LICENCE_SERVER_URL=https://api.dev.activate.deliverance.ai
LICENCE_PUBLIC_KEY_PEM=-----BEGIN PUBLIC KEY-----\nMIICIjANBgkqhkiG9w0BAQEFAAOCAg8A…\n-----END PUBLIC KEY-----
```

> **Mind the spelling.** It is `LICENCE_` (British) throughout — `LICENSE_SERVER_URL`
> is not read by anything and fails silently, leaving the heartbeat disabled with
> no error to tell you why.

Two things people get wrong:

- **`model-router` needs the PEM too.** It was added for the `llm_gateway`
entitlement (OSA-805). A stack with the key on `api-gateway` and `client-api`
but not `model-router` looks fine until external-invoke denies.
- **`LICENCE_SERVER_URL` is only *read* by `client-api`** (the heartbeat).
Setting it elsewhere does nothing; leaving it off `client-api` silently
disables the heartbeat.

> "Consumed by" means *which service reads the value*, which is what matters
> when you're diagnosing a failure or writing Helm values. It is **not** how many
> containers have it set: in the compose stack `x-service-defaults` applies
> `env_file: .env` to every service, so both variables are present in every
> container regardless. That's expected and harmless — the explicit
> `environment:` entries in `docker-compose.local.yml` exist for the k8s/Helm
> path, where there is no shared `.env`.

### They are seeded for you — but only once

`tools/local-dev.sh` fetches both from the GitHub **`development`** environment's
Actions variables and writes them into `deploy/docker-compose/.env`. No key
material lives in the repo.

The seeding is **skip-if-present** — the guard is `grep -qE "^${LV}=.+"`. A value
already in `.env` is never overwritten, which is what you want when you've pasted
your own, and a trap when you've inherited a stale or truncated `.env` from
somewhere else. It will not be corrected for you.

Verify rather than assume:

```bash
grep -E '^(LICENCE_PUBLIC_KEY_PEM|LICENCE_SERVER_URL)=' deploy/docker-compose/.env \
  | sed -E 's/^(LICENCE_PUBLIC_KEY_PEM)=.*/\1=<set>/'
```

Expect both present, with `LICENCE_SERVER_URL=https://api.dev.activate.deliverance.ai`
for the dev server. If either is missing the script prints:

```
⚠️   LICENCE_PUBLIC_KEY_PEM: not found in the GitHub 'development' environment
     — leaving unset (licence-gated routes deny until you set it in .env).
```

That warning scrolls past in a long build. If licensing misbehaves later, come
back and check this first — then paste the value in from
[Where to get the values](#where-to-get-the-values) and restart the stack.

Store the PEM **single-line with `\n` escapes** — `pemFromEnv()` in
`packages/licence-validator` normalises both forms at runtime, so real newlines
also work, but the script writes the escaped form and `.env` parsers are happier
with it.

## Prerequisites

- [ ] macOS — `tools/local-dev.sh` hard-exits on other platforms
- [ ] Node 22 (`nvm use`), pnpm 11 (`corepack enable`)
- [ ] `gh` authenticated with **`read:packages`** (the private
`@deliverance-ai/licence-types` fetch) **and `repo`** (reading the two
variables from the `development` environment — a token without it seeds
nothing and the licence values stay unset)
- [ ] Docker Desktop or OrbStack running
- [ ] Access to issue a token on the dev licensing server

Check the scopes before you start — without them the seeding step silently
fetches nothing and the build 401s later:

```bash
gh auth status          # expect both 'repo' and 'read:packages' in Token scopes
gh auth refresh -h github.com -s read:packages   # if read:packages is absent
```

## Steps

### 1. Boot the stack

```bash
./tools/local-dev.sh --mode vite
```

Backend services build and run in Docker; the frontend runs natively with HMR.
Watch for two lines confirming the licensing setup took effect:

```
🔑  Seeded LICENCE_PUBLIC_KEY_PEM from the dev environment.
🔒  Dev licence HWID = <UUID> (Mac IOPlatformUUID)
```

The first appears only on the run that actually seeds — on later runs the value
is already in `.env` and the line is absent. That is normal.

### 2. Understand the HWID before you request a token

A licence token is bound to a hardware ID. If the token's HWID doesn't match what
the running stack computes, import succeeds and then every request fails
`licence_invalid`.

Outside Kubernetes, `collectHwid()`
(`packages/licence-validator/src/hwid.ts`) reads `/var/lib/deliverance/hwid`, and
self-generates a throwaway UUID if the file is absent. In compose, the
**`hwid-seeder`** one-shot service writes that file from `DELIVERANCE_DEV_HWID`
(your Mac's `IOPlatformUUID`) into the shared `deliverance-hwid` volume *before*
`api-gateway`, `client-api` and `model-router` boot — all three must observe the
same value or validation diverges.

Because it's pinned to the logic board rather than randomly generated, a token
issued for this HWID **survives rebuilds and `docker compose down --volumes`**.

> **Trap — `HWID_OVERRIDE` does not do what it looks like.** It is read by
> exactly one thing: `tools/gen-test-licence.mjs`. No application code and no
> compose service reads it. Setting it does **not** change the HWID the stack
> reports, and a `.env` where `HWID_OVERRIDE` differs from the seeded
> `DELIVERANCE_DEV_HWID` will mint self-signed test tokens that the running
> stack rejects. Always take the HWID from the running install (next step), never
> from `.env`.

### 3. Read the HWID from the running install

Log in first — the licence admin routes require authentication.

**Via the UI (easiest):** [http://localhost:3000](http://localhost:3000) → **`/admin/licence`**, which
shows the HWID alongside licence status.

**Via the API:** authenticate against the gateway to get a `dlv_session` cookie,
then reuse the jar:

```bash
curl -s -c cookies.txt -X POST http://localhost:8000/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"you@deliverance.ai","password":"…"}'

curl -s -b cookies.txt http://localhost:8000/client/v1/admin/licence/hwid
```

This endpoint stays reachable while unlicensed — see [What stays reachable](#what-stays-reachable-while-unlicensed).

### 4. Issue a token on the dev licensing server

Against the dev licensing service (`https://api.dev.activate.deliverance.ai`),
issue a token bound to **the HWID from step 3**, with the tier/feature slugs you
need to exercise. This step happens in the
[licensing](https://github.com/Deliverance-AI/licensing) service, not in
os-platform — there is deliberately **no in-product "activate online" button**
(removed in os-platform#1225: both inputs to the old HWID-challenge flow were
public, so anyone who learned a HWID could pull that licence's token).

Pick slugs deliberately — entitlement gating is real, and a token without a slug
denies that feature. See the
[slug table](../deployment/licensing.md#tier-entitlements-osa-805).

### 5. Import the token

UI: **`/admin/licence`** → **Import Licence Token** → paste the token JSON.

API:

```bash
curl -s -X POST http://localhost:8000/client/v1/admin/licence/import \
  -H 'Content-Type: application/json' -b cookies.txt \
  --data @token.json     # 201 on success
```

**Import through the gateway (port 8000), not client-api directly.** The
gateway's licence middleware holds a 5-minute in-process cache. It is cleared by
a hook on the gateway's *proxy* route for `/client/v1/admin/licence/import`,
which fires on a `201` — so a token imported via the gateway takes effect on the
very next request. Reach client-api directly and the gateway never sees the
`201`, leaving stale `451`s for up to five minutes. (The same hook covers
`/admin/licence/trial/verify/confirm`.) In the compose stack client-api isn't
published to the host anyway, so going through the gateway is the natural path —
but it matters if you `exec` into a container.

## Verification

```bash
curl -s -b cookies.txt http://localhost:8000/client/v1/admin/licence/status
```

Expect `activated: true`, `valid: true`, and your slugs in `features`. Then load
the app — the unlicensed banner in `AppShell` should be gone and secured routes
should work.

Confirm at the database level if you want certainty:

```bash
docker compose -f deploy/docker-compose/docker-compose.yml \
               -f deploy/docker-compose/docker-compose.local.yml \
               exec -T postgres psql -U deliverance -d deliverance_dev \
  -c "select hwid_at_activation, activated_at, revoked_at from licensing.active_licence;"
```

## What stays reachable while unlicensed

The licence middleware is a `preHandler` on the gateway's **`secured`** scope
(`packages/api-gateway/src/index.ts`), which covers `/client/*`, `/index/*` and
`/mcp/*`. Registered outside that scope, and therefore always reachable:
`/health`, `/auth/*`, `/setup-status`.

Within the secured scope, `LICENCE_EXEMPT_RE` additionally lets through:

- `/client/v1/admin/licence/**` — so you can always recover an install
- `/client/v1/licence/features`
- `/client/v1/auth/**`

These are exempt from the **licence** check only — they still sit behind the auth
hook, so they return `401` unauthenticated. "Exempt" means an authenticated admin
can always reach them on an unlicensed install, not that they are public.

> **Middleware order matters when testing.** Hooks run auth → plane-guard →
> licence. An **unauthenticated** request to a secured route returns `401` and
> never reaches the licence check — so `curl` without a session shows `401` on an
> unlicensed stack and looks deceptively healthy. You must be logged in to
> observe the `451`.

## Trial mode (alternative to a token)

To exercise the self-served 30-day trial instead of importing a token, set in
`.env` (consumed by `client-api` only):

```bash
SELF_SERVE_TRIAL_ENABLED=true
```

An active trial short-circuits `enforceLock` exactly like a valid licence
(`if (licence.trial?.active) return;`). A trial is only available **before**
activation — with a licence already active the endpoint refuses. Trials are
backed by a `trial_start` row in `licensing.audit_log`, which also counts as
prior-activation evidence for the tamper-aware unlicensed policy.

## Airgapped fallback — self-signed token

`tools/gen-test-licence.mjs` mints a self-signed token for offline testing:

Pass it the HWID the stack actually reports — read it straight out of the shared
volume rather than trusting `.env`:

```bash
HWID=$(docker compose -f deploy/docker-compose/docker-compose.yml \
                      -f deploy/docker-compose/docker-compose.local.yml \
                      exec -T api-gateway cat /var/lib/deliverance/hwid)
node tools/gen-test-licence.mjs "$HWID" "my-test-customer"
```

It emits a public key PEM, the signed token JSON, and a ready-made SQL `INSERT`.

**It generates its own RSA keypair**, so using it means replacing
`LICENCE_PUBLIC_KEY_PEM` in `.env` with the PEM it prints and restarting the
three consuming services. That takes you off the real dev trust chain — good for
testing enforcement mechanics, not for validating the dev-server flow. Put the
real key back afterwards.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `451 licence_required` on every secured route | No active licence row | Import a token (steps 3–5) |
| `451 licence_invalid` right after a successful import | Token HWID ≠ runtime HWID | Re-read the HWID from `/admin/licence/hwid` and re-issue. Suspect `HWID_OVERRIDE` |
| `verification_failed` on import | `LICENCE_PUBLIC_KEY_PEM` missing, truncated, or from the wrong environment (prod/staging key against the dev server) | Re-paste from 1Password → Engineering → `LICENCE_PUBLIC_KEY_PEM - Development`, or delete the line and re-run `local-dev.sh` to re-seed |
| Last heartbeat shows "Not configured" | `LICENCE_SERVER_URL` unset on `client-api` — or misspelled `LICENSE_` | Set `LICENCE_SERVER_URL=https://api.dev.activate.deliverance.ai` in `.env` and restart `client-api` |
| External invoke / OpenAI-compatible endpoint denies with a valid licence | `model-router` missing the PEM, or token lacks `llm_gateway` | Check `model-router`'s env; check the token's slugs |
| `401` where you expected `451` | Not logged in — auth runs before licence | Authenticate first |
| Everything works with no licence at all | Fresh install with no activation evidence fails **open** by design | Expected. See the tamper-aware policy in [Licensing configuration](../deployment/licensing.md) |
| `ERR_PNPM_FETCH_401 … @deliverance-ai/licence-types` | `gh` token lacks `read:packages` | `gh auth refresh -h github.com -s read:packages` |

### Nothing at all works and there is no admin user

Separate failure, easily confused with a licence problem. On a **fresh** database
`BOOTSTRAP_ADMIN_PASSWORD` must be set in `.env` before first `up`, or migrate
logs:

```
[migrate] WARNING: bootstrap admin seed skipped — BOOTSTRAP_ADMIN_PASSWORD is
not set. No administrator will exist and there is no public setup wizard
```

There is no public setup wizard, so with no admin you cannot log in — and
therefore cannot reach `/admin/licence` to fix the licence either. Set the
variable and re-run migrate, or seed a user directly in the database.

## Related

- Code: packages/api-gateway/src/middleware/licence.ts,packages/licence-validator/src/hwid.ts,packages/licence-state/, packages/client-api/src/routes/licence.ts
- `deploy/docker-compose/docker-compose.local.yml` — the `hwid-seeder` service
