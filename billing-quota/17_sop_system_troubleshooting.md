# 17 · Troubleshooting

**What this is for.** The messages you will actually see from the quota library, `quotactl`, billing and payment, in their own words, with what each means and what to do. Start with the three read-only looks, then find your message.

**Before you start.**
```sh
quotactl capabilities --config ./quota-config.json | jq '{Enforcement, ShadowMode, Billing, Payment, CreditGrant, WhyOff}'
quotactl doctor --config ./quota-config.json --json
quotactl doctor --money --config ./quota-config.json      # v0.3.2: the money checklist (SOP 19); Python: python -m ab0t_quota doctor --money
authsetup --env <env> status --verify                      # are the billing/payment keys live? (Ally SOP 16 for authsetup itself)
```
`capabilities` and `doctor` connect to your declared stores (and would create declared DynamoDB tables); they start no loops. `doctor --money` runs no `Setup` and contacts nothing unless you add `--live`.

## Quota library: start-up

| you see | it means | do |
|---|---|---|
| `config: no config file found (set QUOTA_CONFIG_PATH or place quota-config.json in CWD)` | wrong path | `QUOTA_CONFIG_PATH` (not `AB0T_QUOTA_CONFIG_PATH`) |
| `quota.Setup: validate config: config: tiers[] is required` and the other `validate` strings in SOP 04 | config | fix the named field |
| `ab0t-quota-go config error [QUOTA-CFG-001] — Redis counter store URL is not declared.` | no `storage.redis_url` / `QUOTA_REDIS_URL` | declare it; `"memory://"` for one dev process |
| `DECLARED REDIS UNREACHABLE/UNAUTHENTICATED (D-2) — refusing to start` (after `declared Redis unreachable — retrying within the D-2 budget`) | URL/password/network | fix; `storage.connect_retry_seconds` is the budget |
| `quota: unsafe Redis counter store (eviction)` · `quota: Redis cannot run the counter's Lua scripts` · `quota: Redis below the supported version floor` · `quota: unsupported or unverifiable Redis topology` | Redis violates a gate | no eviction policy, allow scripting, Redis 7, single node; `quotactl provision --emit compose` for a conforming definition |
| `REDIS TOPOLOGY UNSUPPORTED/UNVERIFIED (D-71) — refusing to start` | cluster or unverifiable | single node, or `storage.redis_cluster_confirmed_disabled: true` after you have checked |
| `quota.Setup: storage.redis_key_prefix="x" is not permitted — …` | custom prefix | remove it |
| `quota.Setup: enable_paid but the billing chain is SEVERED — <link>` (v0.1.10 adds `Paid mode is on because …; … pass Options.EnablePaid=&false`) | paid mode gate; setting `BILLING_SERVICE_URL` (or the old `AB0T_QUOTA_BILLING_URL`) turns paid mode on | fix the link (outbox store, `sns_topic_arn`, …); not metering yet (limits and/or sign-up credit only): `Options.EnablePaid=&false` on both versions (SOP 05 step 4); `outbox.allow_ephemeral: true` is dev only and leaves `q.Healthy()` false |
| `quota.Setup: CreditGranter is quota.BillingCreditGranter(nil) but billing is not wired — …` (v0.1.10) | built-in granter without a billing URL | set `BILLING_SERVICE_URL` and `BILLING_SERVICE_API_KEY` (SOP 03 step 3; SOP 10 step 2) |
| `quota config: …` WARN lines (v0.1.10; also `Capabilities.ConfigWarnings`) | a config value that fails open: enforcement off, a `reset_period` that never resets, a limit naming no resource, an unknown `billing_model` / `trigger` / `dedup` / `lifecycle` / `destination` | fix the named field (SOP 04); on v0.1.9 the same mistakes are silent |
| `AB0T_QUOTA_CONFIG_PATH is set but IGNORED …` (v0.1.10) | wrong variable name, on both versions | rename it to `QUOTA_CONFIG_PATH` |
| `handler-ledger table has no GSI1/GSI2 …` (v0.1.10) | a DynamoDB handler-ledger table created by v0.1.9; `QueryByUser` / `QueryByStatus` / `DeleteUser` fail with `ValidationException` | add the two indexes (SOP 15 step 5) |
| `PREFLIGHT RE-VERIFICATION IS OFF (D-79)` and `q.Healthy()` false | counters on Redis, no reconciler loop | SOP 13 "If it goes wrong" |
| `billing heartbeat failed` every minute (v0.1.9) · one INFO `billing heartbeat: billing serves no heartbeat route — heartbeat stopped (harmless; nothing depends on it)` (v0.1.10) | billing has no heartbeat route | harmless; ignore |
| `KEYSPACE BOOT GUARD refused to start (K-8, spec §3.3)` · `QUOTA-CFG-011` · `QUOTA-CFG-012` | keyspace step out of order | SOP 16 D |
| `quota.Setup: tier provider: tier_provider.type unknown: "billing"` | typo | `jwt`, `static`, `mesh` |
| `mesh provider: no Lookup wired (call SetLookup at startup)` (Go) | `mesh` with no `default_tier`, and billing not wired (v0.3.2) or a library older than v0.3.2 | set `BILLING_SERVICE_URL` / `BILLING_SERVICE_API_KEY`, or upgrade (SOP 09 step 2); `jwt` is no fix, ab0t tokens carry no tier claim |
| `quota config: tier_provider "mesh" cannot reach billing (…): every customer resolves to default_tier "free", paying or not` (Go v0.3.2; Python 0.7.3 warns the same for `mesh` with no billing key) | the tier source cannot ask billing | set `BILLING_SERVICE_URL=https://billing.service.ab0t.com` and `BILLING_SERVICE_API_KEY` (Python: the key) |
| `tier "free": billing_model "free_tier" is another name for "capacity_only" (…); both libraries accept it — write "capacity_only" to silence this warning` (0.7.3 / v0.3.2) | you used another library's name (`free_tier`, `enterprise`, `metered_billing`); it works, with the same meaning | optional: write the canonical name (`capacity_only`, `metered`) (SOP 04) |
| `tier "pro": credit_grant.trigger "scheduled_period_start" is accepted but neither library fires it yet — this grant is never given …` (0.7.3 / v0.3.2) | neither library runs a periodic refill: that grant is never given | replace it (SOP 04) |
| `DEPRECATED env AB0T_MESH_… supplied the … value` (Python) · ``ab0t-quota: deprecated env var names in use — rename them to the names `authsetup connect` prints …`` (Go) | an old env name is in use | rename to the names `connect` prints (SOP 03 step 3); the old ones still work |
| `PAID MODE OFF: enable_paid=True but no billing/payment API key is set …` (Python 0.7.3 ERROR when the config declares money; 0.7.2: one WARNING `… skipping paid-tier wiring`); capability `paid: OFF — …` | paid mode is on in code but no key: **nothing reaches billing**, and no sign-up gift is granted | set `BILLING_SERVICE_API_KEY` / `PAYMENT_SERVICE_API_KEY`, or `enable_paid=False` on purpose (SOP 19) |
| Python start-up log `auth-event webhook setup failed: name 'provider' is not defined` (0.7.2 and earlier) | that release never registered the sign-up handler: **no gift was ever granted through `setup_quota`** | upgrade to 0.7.3 (SOP 10 step 2) |
| Python capability `credit_grant: off(…)` | the gift is not wired; the brackets name why (`enable_paid=False`, no billing key, `AB0T_CONSUMER_ORG_ID not set`, `AB0T_AUTH_WEBHOOK_SECRET not set`) | set what it names (SOP 10 step 2) |
| `HANDLER-LEDGER TABLE UNSAFE (D-76/D-82)` · `DDB STORE UNSAFE (D-76)` | DynamoDB table lacks PITR/encryption facts | fix the table or confirm with `storage.ddb_pitr_confirmed` |
| `panic: middleware.Guard: Identity required` / `Router required` | wiring | pass both callbacks |

## Quota library: at request time

| you see | it means | do |
|---|---|---|
| `503 {"detail":"quota engine error"}` | `Router` returned a key not in config (`engine: unknown resource_key`), or Redis failed, fail-closed | add the resource (SOP 14 step 3); check Redis |
| `401 {"detail":"identity required"}` | `Identity` errored | auth middleware must run first |
| every request `X-Quota-Reason: enforcement_disabled` | `enforcement.enabled` is `false` (or absent, on Go before v0.3.0) | set it |
| after upgrading to Go v0.3.0, requests that were always allowed now get `429` | the config file omits `enforcement.enabled`, which now means enforced (startup warned `enforcement.enabled is not set: the default is now true …`) | intended: shadow first (`"shadow_mode": true`, SOP 06), or write `"enforcement": {"enabled": false}` to keep the old behaviour |
| startup warning `tier "<id>": credit_grant.reset_on_downgrade is not set …` | that tier's grant omits the key; it now loads as `true` (Python always; Go since v0.3.0) | write `true` or `false` explicitly |
| `X-Quota-Reason: shadow_would_deny` with `200` | shadow on | expected; SOP 06 |
| `429 reason tier_not_in_config` | provider returned a tier not in `tiers[]` | add tier / fix map; not softened by shadow |
| `503 reason tier_unresolved` (v0.1.12 and earlier: `200`) | no user/org or lookup failed; fail-closed since v0.2.0 | check claims / provider; opt-out `enforcement.allow_unknown_tier` |
| `429 reason global_kill_switch` | you flipped it | flip back when safe |
| `X-Quota-Reason: per_user_exceeded` | per-user sub-limit (gauges) | expected |
| `recount_fail_open` / `recount_source_unavailable_kept_deny` | truth provider unavailable during a deny | check the provider; gauges fail open, meters keep the deny |
| no `X-Quota-*` headers | exempt path or `Router` returned `""` | expected |
| `quota: idempotency key looks like a bare recyclable resource id …` | strict idempotency mode | use a unique key per operation |
| `lifecycle_settle_RETRY` (paid mode, v0.1.10) | billing answered a settlement with `401`, `403` or a route `404` (rotated key, permission change, wrong base URL); the money event stays pending and is retried | fix the key or URL; the events then settle (on v0.1.9 these were voided) |
| `lifecycle_event_VOIDED` / a void alert with `no_settlement_key` (paid mode, v0.1.10) | a money event carried no `reservation_id`, so it cannot be settled safely (v0.1.9 settled it under a blank key, and billing treated every later one as already seen) | emit lifecycle money events with their reservation id |

## Auth events / credit grants

| you see | it means | do |
|---|---|---|
| `401 {"detail":"invalid signature"}` on every event | `AB0T_AUTH_WEBHOOK_SECRET` differs from the secret the subscription was created with, or the body was re-serialised | put the original secret back, or rotate by replacing the subscription (SOP 10 step 7); re-running `subscribe-events` does not change the secret |
| `404 page not found` on every event | v0.1.9: receiver mounted at its full path without `http.StripPrefix`; v0.1.10: the request reaches a path that does not end in `/_webhooks/auth` | SOP 05 step 2 (v0.1.9: use `http.StripPrefix`; v0.1.10: check the mux and `--prefix`) |
| `405` / `413 {"detail":"body too large"}` (v0.1.10) | not a POST / body over 1 MiB | send POST; something other than auth is calling the receiver |
| `200 {"status":"ignored"}` | no handler for that type | pass `CreditGranter` / register a handler |
| ledger `skipped`, reason `credit_grant trigger is …, not signup: <tier>` (v0.1.10) | the tier's grant is not a sign-up grant (e.g. a monthly refill) | expected; on v0.1.9 such grants were handed out on join (SOP 10 step 1) |
| Go v0.3.1 or earlier: no sign-up gift ever, no ledger row, while `CreditGrant` says `true` | the default handler listens to `org.created` / `user.org_assigned`, which auth never delivers | upgrade to v0.3.2 and re-subscribe once (SOP 10 steps 2–3) |
| Go v0.3.2: `CreditGrant: false`, `WhyOff["credit_grant"]` names the cause | no gift can arrive: `AB0T_AUTH_WEBHOOK_SECRET` unset, or auto-subscribe made no subscription | set what it names; subscribe with the CLI (SOP 10 step 3) |
| `WARNING: auth does not deliver … to webhook subscriptions — a handler on it never runs from a real delivery (delivered: …)` | your `--events` (or a handler) names a type auth never sends | use `auth.user.registered` (+ `org.member.added`); v0.3.2 picks them from `--config` |
| `subscribe-events` refused by auth (`HTTP 422`), or the `AutoSubscribeAuthEvents` log says the create failed | the event list names a type auth does not have (`user.org_assigned`, the v0.3.1 `quotactl` default) | v0.3.2: drop `--events` and pass `--config`; v0.3.1: `--events auth.user.registered` (+`,org.member.added` when opted in) (SOP 10 step 3) |
| right events subscribed, a real sign-up, still nothing delivered | webhook delivery may be off in that environment | ask support whether auth's webhook delivery is on there (SOP 10) |
| a service account or AI agent received the member-joined gift | `org.member.added` is sent for them too (`join_method: "service_account"`) and the gift does not skip them | SOP 10 step 2: keep `grant_on_member_joined` off there, or your own handler that skips them |
| a person who joined with an existing account got no sign-up gift | `auth.user.registered` is sent only for a new account; a join is `org.member.added` | opt in with `"auth_events": {"grant_on_member_joined": true}` and subscribe the webhook to `org.member.added` (Go v0.3.0, Python 0.7.1; SOP 10) |
| startup refuses: `auth_events` … `Allowed: grant_on_member_joined` / `expected true/false` | a typo or a non-boolean in the `auth_events` block | the block takes only `grant_on_member_joined`, a boolean |
| `WhyOff credit_grant: no CreditGranter supplied; default handler not registered` | as it says | SOP 10 step 2 |
| `auth-event auto-subscribe skipped: missing one of AB0T_AUTH_AUTH_URL, AB0T_AUTH_ADMIN_TOKEN, AB0T_AUTH_WEBHOOK_PUBLIC_URL, AB0T_AUTH_WEBHOOK_SECRET` | CLI or `AutoSubscribeAuthEvents` env | set all four |
| v0.1.9: `subscription_id:` printed empty, with `auth-event auto-subscribe: create failed err="HTTP 401: …"` (exit code still `0`) · v0.1.10: non-zero exit naming `HTTP 401` (token rejected or expired) or `HTTP 403` (token lacks `events.read` / `events.subscribe` / `events.delete`) | admin token expired or lacks a permission; nothing registered | fresh token, re-run |
| `subscribe-events`: `subscription … exists but …` naming `--rotate-secret` (v0.1.10) | the existing subscription listens to other events (after a v0.3.2 upgrade: `[org.created user.org_assigned]`), is disabled, or signs with a different secret | `quotactl subscribe-events --config quota-config.json --rotate-secret`, then backfill the gap (SOP 10 steps 3, 7) |
| ledger `failed_permanent` with `billing promotional-credit: HTTP 403` (or your granter's own message) | billing refused your grant | key permissions (SOP 03 step 5); `404` means the granter posts to the wrong path (SOP 10 step 2); after the fix re-send with `quotactl backfill` (`replay` of the same event is a no-op) |
| `quotactl events` shows nothing (v0.1.9) · refuses with `this CLI cannot reach your service's handler ledger` (v0.1.10) | the standalone CLI has no access to your ledger (v0.1.9 read an empty in-memory stub) | `q.LedgerStore.QueryByUser` / `QueryByStatus` inside your service |
| `replay` / `backfill` exit non-zero (v0.1.10) | at least one event was not accepted (or `backfill` ran without `--target` / secret) | read the per-event `HTTP <status>` lines; on v0.1.9 these exit `0`, so read them anyway |

## Billing (your key → billing)

| status | detail (verbatim) | do |
|---|---|---|
| 401 | `Authentication token not provided` / `Invalid token` | header `X-API-Key`; right provider's key |
| 403 | `{"error":"PERMISSION_DENIED","message":"One of permissions required: billing.write.usage, …"}` | tier upgrade (SOP 03 step 5) |
| 403 | `Access denied - different organization` (`details.required: billing.cross_tenant`) | cross-customer capability missing (SOP 03 step 5); the server names the legacy permission |
| 403 | `Access denied - missing resource organization` | org missing from path |
| 403 | `Access denied - an organization cannot issue value to itself` | call as your service identity for a *customer* org |
| 400 | `request_id is required for usage idempotency` | add `request_id` |
| 400 | `Request body org_id does not match URL path` | body = path |
| 400 | `Insufficient balance for debit operation` | only when negative usage is disallowed on that deployment; show top-up |
| 400 | `Billing account already exists for organization: <org>` | you did not need `POST /accounts` |
| 402 | validate-access: `{"reason":"insufficient_balance","required_topup":…}` · reserve: `{"error":"insufficient_balance","message":"Insufficient balance for reservation",…}` · commit: `Insufficient balance for additional charge` | show `required_topup`; SOP 07 step 4 |
| 404 | `Reservation not found` · `Reservation not found or expired` · `Billing account not found` (transactions only) | re-reserve with a new `request_id`; `GET /balance` creates the account |
| 409 | `Duplicate usage request in progress for request_id` · `Duplicate request in progress for idempotency key` | concurrent twin; retry same key |
| 409 | `Prior request did not complete; retry with same request_id` · `Prior commit request did not complete; retry with same reservation_id` | retry with the **same** key |
| 409 | `Concurrent reservation update conflict; retry request` (and commit/refund/balance variants) | retry |
| 409 | `Reservation is not eligible for settlement` · `Reservation has already been settled` | look at the books; never infer |
| 409 | `Reset rejected: source tier mismatch` | correct refusal; credit preserved on purpose |
| 403 | `{"code": "HOLD_NOT_OPENED_BY_CALLER"}` `Only the service that opened this hold may settle or release it` | close the hold with the credential (or org) that opened it (SOP 11 step 8) |
| 403 | `{"code": "BRIDGE_SELF_RELEASE_FORBIDDEN"}` `An organization cannot release its own quota slots` | bridge mode: decrement with your service's key, not the customer org's (SOP 11 step 8) |
| 400 | `{"code": "AMOUNT_ABOVE_LIMIT"}` `Reservation amount exceeds the per-reservation maximum` | smaller holds, or ask the platform team about the ceiling |
| 403 | on `PUT /billing/price-list/<service>`, `{"code": "CATALOG_PUBLISHER_NOT_BOUND"}`; seen as `price_list` / `PriceList` = `refused(403: billing has not bound this service name to your account yet — not a key problem; run authsetup status and send its price-list request to ab0t support; retrying every 6h)` (0.7.2 / v0.3.1: `refused(403)`, logging "check the service's billing key and its permissions") | billing has not bound your service name to your service account. Not your key. `authsetup status` → send ab0t support the request block (SOP 11 step 7); the library retries every 6 h (28 times at most, then `… gave up after 28 retries — restart the service to try again)`). Harmless while billing's price check only alerts |
| 422 | `{"code": "PRICE_NOT_DECLARED"}` `No price is declared for this product` · `{"code": "PRICE_MISMATCH"}` `The rate differs from the declared price for this product` | declare the product in `pricing.products` / send the declared rate (SOP 11 step 7) |
| 422 | `estimated_cost must be positive` · `estimated_cost exceeds maximum allowed (100,000)` · `must be a decimal number` · `must not be negative` · `exceeds maximum allowed (1,000,000)` · blank `idempotency_key` | your body |
| 429 | `Reserve rate limit exceeded (60/min/org).` · `{"error":"daily_limit_exceeded",…}` · `monthly_limit_exceeded` | back off; show `reset_time` |
| 503 | `Quota service temporarily unavailable` · `Quota module not initialized` | billing's quota module; platform team |

## Payment (your key → payment)

| status | detail (verbatim) | do |
|---|---|---|
| 403 | `One of permissions required: payment.write, …` | tier upgrade (SOP 03 step 5) |
| 403 | `Access denied to organization data` · `Organization access denied` | cross-customer capability |
| 403 | `Cross-organization payment method operations are not supported` | use the portal (SOP 07 step 5) |
| 403 | `Insufficient permissions for checkout processing` · `This plan requires authentication` | `process_if_complete` needs `payment.write`; plan not anonymous |
| 400 | `Customer email is required for checkout` | pass `customer_email` as a gateway |
| 400 | `{"error":"Amount exceeds maximum allowed","amount_interpreted":"$…"}` · `Amount seems too high` | you sent cents |
| 400 | `No pricing available for plan <id>` · `Price <id> is not valid for plan <id>` · `Plan <id> is not available for subscription` | fix the plan/price |
| 400 | `Cannot create portal session: no Stripe customer found for this organization` | customer never checked out |
| 404 | `Plan <id> not found for organization <org>` · `Subscription not found` · `Organization not found` (non-UUID org) | ids |
| 409 | `Checkout for this plan was already completed for this email within the past minute.` | reuse the session |
| 422 | `plan_id is required for subscription creation` · `price_id is required when plan has zero or multiple active prices` | body |
| 503 | `Checkout temporarily unavailable; please retry.` | retry with backoff |

Two error shapes exist: the auth layer's `{"error","message","details"}` and the services' own `{"detail": …}`.

## Chains to walk

**Paid but still on free** (SOP 08, 09): Stripe delivered with 2xx? → payment logged the tier sync (or `tier_resolution_unresolved` → unmapped price)? → `GET /billing/{org}/tier` changed? → your tier source reads billing (not `jwt` on ab0t tokens; Go: v0.3.2 with the billing URL and key; key holds the cross-customer capability)? → cache TTL passed? (`doctor --money --live --org <org> --expect-tier <tier>` answers the last three in one go.)

**Plan credit missing, but the balance went up by the amount paid** (SOP 08 step 6): that is payment's default for subscription invoices, not a fault; plan credit needs the Python Stripe route set up with support.

**Price list not accepted** (SOP 11 step 7): `refused(403: …)` → binding (`authsetup status`, then support); `refused(422)` → the list's content; `unsupported(404)` → that billing has no price-list route; `off(…)` → read the reason.

**Credit granted but balance 0** (SOP 10): ledger row `success` with a side-effect id? → billing call `403/422`? → right bucket (`credit_balance` vs `subscription_credit`)? → stale balance cache (`source: cache`)?

**Counter wrong**: `quota.drift_detected` in logs? → `ReconcileOrg` report (`repaired` / `no_truth_source`)? → a termination path missing `Release`? Never `redis-cli SET`.

## If it goes wrong beyond this page

Collect the `quotactl capabilities` output (it is JSON) or your start-up capability line, `quotactl doctor --json`, `doctor --money --json`, the failing request/response with ids (never keys), and the relevant `authsetup --env <env> status --json`. Send to `platform-team@ab0t.com`.

## Coming

- **`quotactl explain <reason|status>`** printing this table's row. *Today:* this page.
- **Server error bodies without legacy permission names.** *Today:* `details.required: billing.cross_tenant` and similar.
- **A client-visible reconciliation feed from payment** (`tier_sync_failed`). *Today:* ask.

## Next

SOP 18, security and money rules.
