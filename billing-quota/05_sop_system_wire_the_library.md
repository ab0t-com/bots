# 05 · Wire the quota library into your service

**What this is for.** Putting the quota decision in front of your API: a middleware that checks the caller's org and tier against `quota-config.json`, adds `X-Quota-*` headers, and denies with a `429` your frontend can show. Go first (`ab0t-quota-go`), then the Python equivalent (`ab0t-quota`).

**Before you start.** SOP 04's `quota-config.json`. A Redis your service can reach (single node, no eviction, Lua allowed), or `"memory://"` for a single dev process. Your auth middleware already validates the bearer token (Ally SOP 06); the quota library **never parses JWTs itself**.

## Steps (Go)

**1. Install, pinned.** The library is pre-1.0; the version lives in the git tag and breaking changes have shipped as patches, so pin and read the changelog on every bump (SOP 16).
```sh
go get github.com/ab0t-com/ab0t-quota-go@v0.3.2
go install github.com/ab0t-com/ab0t-quota-go/cmd/quotactl@v0.3.2     # the companion CLI; `quotactl --version` prints v0.3.2
```
v0.1.9 still works with the workarounds marked "on v0.1.9" in these SOPs (its `quotactl --version` prints `dev`). Upgrading an existing service: read the library's `migrations/vFROM-to-vTO/MIGRATION.md` for each step and run its read-only checker (SOP 16). v0.1.12 → v0.2.0 is a BREAKING minor: an unresolved tier is now refused (`503`, `reason: tier_unresolved`) instead of admitted with no limit. v0.2.0 → v0.3.0 changes one default: a config file that omits `enforcement.enabled` now runs **enforced** (it allowed everything before); write the key either way (SOP 16). v0.3.1 → v0.3.2 is a patch with one thing to do if you give a sign-up gift: re-subscribe once (SOP 10 step 3).

The library's `README.md` is current from v0.1.10: its minimal example is `examples/basic/main.go` verbatim. **On v0.1.9** the README is stale: its "minimal example" (`quota.Config{…}`, `qctx.Mount`, `CheckBundle`, `quota.WriteDenial`) and its env-var table describe an older API and do **not** match the code; use the surface below (it compiles against both versions) and `examples/basic/main.go`.

**2. Start it and guard your routes.**
```go
import (
    "github.com/ab0t-com/ab0t-quota-go/engine"
    "github.com/ab0t-com/ab0t-quota-go/quota"
)

q, err := quota.Setup(ctx, quota.Options{ConfigPath: "quota-config.json"})
if err != nil { log.Fatal(err) }                      // refuses to start on a bad config or an undeclared Redis
defer q.Close(context.Background())

guard := q.Middleware(quota.MiddlewareDeps{
    Identity: func(r *http.Request) (userID, orgID string, err error) {
        a := actorFrom(r.Context())                   // what your auth middleware stored after ValidateToken
        return a.UserID, a.OrgID, nil
    },
    Router: func(r *http.Request) (resourceKey string, cost float64) {
        switch {
        case r.Method == "POST" && r.URL.Path == "/api/invoices": return "invoicer.invoices", 1
        default:                                                  return "invoicer.api.requests", 1
        }                                              // return "" to skip quota for a route
    },
    Exempt:   []string{"/healthz", "/api/quotas/"},
    FailOpen: false,                                   // 503 when the engine cannot decide; true = let it through
})
mux.Handle("/api/", guard(apiHandler))
mux.Handle("/api/quotas/", http.StripPrefix("/api/quotas", q.WebhookHandler()))   // receives /api/quotas/_webhooks/auth (SOP 10)
```
`Identity` and `Router` are required; the guard panics at construction without them (`middleware.Guard: Identity required`). The bearer token is placed in the request context for the `jwt` tier provider (v0.1.10 recognises `Authorization: bearer …` in any case; v0.1.9 only the exact `Bearer ` prefix).

The auth-event receiver mount shown, with `http.StripPrefix`, works on both versions. *On v0.1.10* the receiver answers any path ending in `/_webhooks/auth`, so the full-path form `mux.Handle("/api/quotas"+authevents.WebhookPath, q.WebhookHandler())` works too (a non-POST gets `405`, a body over 1 MiB `413`). *On v0.1.9* the receiver answers only on its own path (`/_webhooks/auth`), so that full-path form answers every event with `404 page not found` and no sign-up credit is ever granted: keep `http.StripPrefix`.

**3. Spend after the work.** The guard only **checks**. Counters move only when you say so. `Spend` returns the new running total and an error; `Release` returns an error:
```go
// after the invoice was really created:
if _, err := q.Spend(r.Context(), engine.CheckInput{UserID: a.UserID, OrgID: a.OrgID, ResourceKey: "invoicer.invoices", Cost: 1}); err != nil {
    log.Printf("quota spend: %v", err) // the invoice exists: log it and reconcile later (SOP 13), do not fail the request
}
// gauges: Spend when a seat is taken, Release when it is freed
if err := q.Release(r.Context(), engine.CheckInput{UserID: a.UserID, OrgID: a.OrgID, ResourceKey: "invoicer.seats", Cost: 1}); err != nil {
    log.Printf("quota release: %v", err)
}
```
Check before, spend after: spending before the work over-counts; checking without spending means counters never advance. Every termination path (delete, crash cleanup, idle timeout) must release gauges.

**4. Point it at Redis and billing.**
```
QUOTA_CONFIG_PATH=/etc/invoicer/quota-config.json      # else ./quota-config.json, then /etc/ab0t/quota-config.json
QUOTA_REDIS_URL=redis://quota-redis:6379/0             # used when storage.redis_url is empty or interpolates it
BILLING_SERVICE_URL=https://billing.service.ab0t.com
BILLING_SERVICE_API_KEY=<billing key, SOP 03>
PAYMENT_SERVICE_URL=https://payment.service.ab0t.com
PAYMENT_SERVICE_API_KEY=<payment key, SOP 03>
```
These are the names `authsetup connect` prints, read first since v0.2.0. The old `AB0T_QUOTA_BILLING_URL/_TOKEN` and `AB0T_QUOTA_PAYMENT_URL/_TOKEN` still work with one deprecation warning (on v0.1.12 and earlier they are the only names read). Besides those, only names starting `QUOTA_`, `AB0T_QUOTA_`, `AB0T_AUTH_` (and the AWS SDK's) are read. A bare `REDIS_URL` or `AUTH_SERVICE_URL` is ignored. The config path variable is `QUOTA_CONFIG_PATH`: `AB0T_QUOTA_CONFIG_PATH` is not read on either version (v0.1.10 logs a warning when it is set). With no billing URL the library starts with billing **off** and says so (`WhyOff: "BILLING_SERVICE_URL not set (deprecated name: AB0T_QUOTA_BILLING_URL)"`).

Setting `BILLING_SERVICE_URL` also tells the library you mean to bill (paid mode). Until the durable outbox from SOP 11 step 6 is in place, `Setup` then refuses to start. If this service does not meter usage into billing yet (limits and/or sign-up credit only, SOP 10), say so in code, on both versions:
```go
paidOff := false
q, err := quota.Setup(ctx, quota.Options{ConfigPath: "quota-config.json", EnablePaid: &paidOff})
```
Billing then reports `OFF (paid disabled)` and `q.Healthy()` is not degraded by it. **Remove `EnablePaid: &paidOff` the day you start charging for usage** (SOP 11): while it is set, nothing is sent to billing for priced resources and no warning says so beyond that capability line (money safety checklist, SOP 19). The config flag `"outbox": {"allow_ephemeral": true}` (SOP 04's example has it; dev only) also lets the service start, but with billing reported as a severed chain and `q.Healthy()` false, so prefer `EnablePaid`. If you only enforce limits and grant no credit, you can also leave the billing URL unset until SOP 11 (with `tier_provider: mesh`, v0.3.2 then warns that every customer resolves to `default_tier`: set the billing URL and key as soon as any tier is paid for).

**5. Prove it loaded.**
```sh
quotactl capabilities --config ./quota-config.json | jq '.Enforcement, .ShadowMode, .Billing, .Payment, .CreditGrant, .WhyOff'
curl -sI -H "Authorization: Bearer $USER_TOKEN" https://invoicer.dev.acme.example/api/invoices | grep -i x-quota
curl -sI https://invoicer.dev.acme.example/healthz | grep -ci x-quota          # 0: exempt routes carry no headers
```
`capabilities` connects to the declared Redis (PING, script load) and would create DynamoDB tables if you declared them; it starts no background loops.

## Steps (Python, FastAPI)

```
pip install "ab0t-quota[all] @ git+https://github.com/ab0t-com/ab0t-quota.git@v0.7.3"
```
```python
from ab0t_quota import setup_quota
app = FastAPI()
setup_quota(app, enable_paid=False)                # reads quota-config.json (required); limits only, no billing yet

@app.post("/api/invoices")
async def create_invoice(request: Request, user: InvoiceWriter):
    quota = request.app.state.quota
    await quota.check_bundle(user.org_id, "invoice_create", user_id=user.user_id)     # raises HTTP 429 on deny
    inv = await create(...)
    await quota.increment_bundle(user.org_id, "invoice_create", user_id=user.user_id)
    return inv
```
`enable_paid` defaults to `True`, which wires the paid-tier surface. It reads the keys `BILLING_SERVICE_API_KEY` / `PAYMENT_SERVICE_API_KEY` (SOP 03 step 3; `AB0T_MESH_API_KEY` is only the last fallback); the billing and payment URLs default to `https://billing.service.ab0t.com` and `https://payment.service.ab0t.com`, so there is nothing to set for them and, for the checkout, portal and Stripe routes, `AB0T_CONSUMER_ORG_ID`. **With `enable_paid=True` and no key, Python keeps serving with nothing reaching billing**: from 0.7.3 it logs an ERROR when the config declares money and the capability reads `paid: OFF — …` (0.7.2: one WARNING, `skipping paid-tier wiring`). **With `enable_paid=False` Python also grants no sign-up gift**: the gift's receiver is mounted only in paid mode with a billing key and `AB0T_CONSUMER_ORG_ID` (capability `credit_grant: off(enable_paid=False: …)`; SOP 10 step 2). Keep it `False` until SOP 11 if you give no gift, then check the capabilities after the switch (SOP 19). Python 0.7.2 and earlier never registered the gift at all: use 0.7.3. Python refuses `"memory://"`, offers `engine_mode: "bridge"` (hosted enforcement, no Redis of your own), and ships `python -m ab0t_quota provision|preflight|doctor|subscribe-events|events|replay|backfill` (`doctor --money` from 0.7.3, SOP 19). Both runtimes read the same file format, but some values are accepted by only one (SOP 04 step 3) and the defaults for the tier source differ (SOP 04 step 4); the full list is in SOP 16 B. For anything Python-specific beyond this page, the library's own `README.md` is the reference.

## What you'll see

Start-up logs one line per capability (`ab0t-quota capabilities`), `redis reachability verified (D-2/GT-T1): PING ok`, and `counter store resolved`. Allowed requests carry `X-Quota-Resource`, `X-Quota-Tier`, `X-Quota-Reason: under_limit`, `X-Quota-Limit`, `X-Quota-Remaining`, `X-Quota-Used`; near a threshold also `X-Quota-Warning`. A denial is:
```
HTTP/1.1 429  Content-Type: application/json
{"detail":"Quota exceeded for invoicer.invoices: 20/20 (tier: free).","reason":"exceeded",
 "resource":"invoicer.invoices","tier":"free","used":20,"limit":20,"upgrade_url":"https://invoicer.acme.example/upgrade"}
```
The Python middleware also sends `Retry-After` (60 seconds unless the engine knows better); the Go middleware sends none on either version, so a Go service's clients must back off on their own.
Other reasons you will meet: `near_warning`, `near_critical`, `burst_consumed` (allowed, warned), `unlimited`, `shadow_would_deny` (allowed; SOP 06), `tier_unresolved` (refused with `503` since Go v0.2.0 — fail closed; `"enforcement": {"allow_unknown_tier": true}` admits it with no limit, logged; v0.1.12 and earlier allowed it), `tier_not_in_config` (denied), `global_kill_switch` (denied), `enforcement_disabled` (allowed).

## If it goes wrong

- `ab0t-quota-go config error [QUOTA-CFG-001] — Redis counter store URL is not declared.` — set `storage.redis_url` or `QUOTA_REDIS_URL`; `"memory://"` for one dev process.
- `DECLARED REDIS UNREACHABLE/UNAUTHENTICATED (D-2) — refusing to start` after retrying for `connect_retry_seconds` — the library never degrades to memory silently any more. Fix the URL or the password (`storage.redis_password`; a conflicting URL-embedded password logs a warning).
- `quota: unsafe Redis counter store (eviction)` / `quota: Redis cannot run the counter's Lua scripts` / `quota: unsupported or unverifiable Redis topology` — your Redis violates a gate: no `maxmemory-policy` eviction, scripting allowed, single node (or confirm with `storage.redis_cluster_confirmed_disabled`). `quotactl provision --local` starts a conforming dev Redis on port 6399; `quotactl provision --emit compose|terraform|acl|iam` prints the artefacts for real infra.
- `503 {"detail":"quota engine error"}` on a route — the `Router` returned a `resource_key` that is not in `quota-config.json` (`engine: unknown resource_key`), or Redis failed at runtime, and `FailOpen` is false. Fix the key; keep fail-closed on spend paths.
- `401 {"detail":"identity required"}` — your `Identity` callback returned an error; the auth middleware did not run first.
- Every request allowed with `X-Quota-Reason: enforcement_disabled` — `enforcement.enabled` is `false` (or, on Go before v0.3.0, missing).
- No headers at all — the path is exempt or `Router` returned `""`.
- Auth events to `/api/quotas/_webhooks/auth` answer `404 page not found` — on v0.1.9, the receiver was mounted at its full path without `http.StripPrefix` (step 2). On v0.1.10 the receiver answers any path ending in `/_webhooks/auth`; a `404` there means the request never reached it (check the mux pattern and the subscription's `--prefix`).
- `Setup` refuses with `quota.Setup: enable_paid but the billing chain is SEVERED — …` right after you set `BILLING_SERVICE_URL` (or the old `AB0T_QUOTA_BILLING_URL`) — paid mode is on without a durable outbox (step 4). Since v0.1.10 the message continues `Paid mode is on because BILLING_SERVICE_URL is set (wiring billing asserts paid mode);` (it names whichever variable you set); if this service does not meter usage into billing yet (limits and/or sign-up credit only), pass Options.EnablePaid=&false`. Pass `EnablePaid: &paidOff` (both versions), or finish SOP 11 step 6.
- The config file you set is not the one loaded — the variable is `QUOTA_CONFIG_PATH`; `AB0T_QUOTA_CONFIG_PATH` is ignored (v0.1.10 warns: `AB0T_QUOTA_CONFIG_PATH is set but IGNORED …`).
- Python: `Quota engine not initialized` — Redis URL, DynamoDB table permissions, or JSON syntax; the Python runtime refuses `memory://` (QUOTA-CFG-005).

## Coming

- **Python refusing to start paid mode half-wired** (as Go does). *Today:* 0.7.3 logs an ERROR and reports `paid: OFF — …`; check the capabilities after you turn paid mode on (SOP 19, `doctor --money`).
- **The Python sign-up gift without paid mode.** *Today:* run paid mode with the billing key and `AB0T_CONSUMER_ORG_ID` set (SOP 10 step 2).

## Next

SOP 06, shadow run, then enforce.
