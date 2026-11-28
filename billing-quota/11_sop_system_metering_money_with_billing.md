# 11 · Metering money with billing

**What this is for.** Charging a customer's billing account for what they use: a known-cost call (record usage), an unknown-cost job (reserve, do the work, commit), and the paths the quota library takes for you when paid mode is on.

**Before you start.** SOP 03 with the write permissions granted (`billing.write.usage`; for reservations `billing.write.reservations`, `billing.write.transactions`, `billing.write.refunds`) and the cross-customer capability. The customer's `org_id`, always from their validated token.

## The shapes

| you know the cost? | do | idempotency |
|---|---|---|
| yes, at the time of the call | `POST /billing/usage/{org}/` | `request_id` in the body (required) |
| no, and the job is short | `POST /billing/{org}/validate-access` then do it, then `POST /billing/usage/{org}/` | `request_id` |
| no, and the job is long or expensive | `POST /billing/{org}/reserve` → work → `POST /billing/{org}/commit`; on cancel `POST /billing/{org}/refund` | `request_id` on reserve; `reservation_id` on commit |
| the job finished after the reservation expired | `POST /billing/{org}/settle` with `settlement_key` = the reservation id | durable, replay-safe |

All paths carry the customer's org in the URL; a body `org_id`, where present, must equal it (`400 Request body org_id does not match URL path`).

## Steps

**1. Record a known-cost usage.**
```
POST https://billing.service.ab0t.com/billing/usage/<customer org id>/        X-API-Key: <billing key>
{ "org_id": "<customer org id>", "user_id": "<user>", "tool_id": "invoicer.pdf_render", "session_id": "<session>",
  "request_id": "invoicer:pdf_render:<correlation id>", "cost": "0.0200", "platform_fee": "0", "metadata": {"invoice_id": "inv_…"} }
→ 200 { "status": "accepted", "message": "Usage will be processed asynchronously", "org_id", "timestamp", "usage_id" }
```
`request_id` is required (`400 request_id is required for usage idempotency`); a replay within 24 h returns the original body. Billing uses your `cost` only when `platform_fee` is sent as well; leave either out and billing prices the row itself from `input_tokens`, `output_tokens`, `compute_time`, `resource_type`, with its fallback rates and a minimum charge. So always send both, and a row that must cost nothing says `"cost": "0", "platform_fee": "0"`. The same holds for the Go library's typed client (`q.Billing.RecordUsage`) on v0.1.9 and v0.1.10: an empty `Cost` or `PlatformFee` is left out of the body, so set both yourself. `cost` is a decimal string, non-negative, at most `1,000,000`. The `/sync` variant answers `"status": "processed"` and is for tests. By default a prepaid balance may go **negative** on usage (billing alerts rather than refusing); set your own `validate-access` gate if you want to refuse.

**2. Check before an expensive call.**
```
POST /billing/<org>/validate-access     { "org_id": "<org>", "user_id": "<user>", "estimated_cost": "2.50", "tool_id": "invoicer.bulk_export" }
→ 200 { "allowed": true, "current_balance", "estimated_impact", "daily_usage", "monthly_usage", … }
→ 402 detail {"reason": "insufficient_balance", "current_balance": "1.10", "estimated_cost": "2.50", "required_topup": "1.40"}
```
Show `required_topup` and the top-up button (SOP 07). A `200` here is advisory; a race can still make `reserve` fail.

**3. Reserve, work, commit.**
```
POST /billing/<org>/reserve   { "org_id", "user_id", "tool_id": "invoicer.bulk_export", "session_id", "estimated_cost": "2.50",
                                "request_id": "invoicer:bulk_export:<job id>" }
→ 200 { "reservation_id": "res_…", "reserved_amount", "expires_at", "available_balance", "session_id" }
→ 402 { "error": "insufficient_balance", "message": "Insufficient balance for reservation", "available_balance", "requested_amount", "required_topup" }

POST /billing/<org>/commit    { "reservation_id": "res_…", "started_at": "…", "stopped_at": "…", "hourly_rate": "1.20", "allocation_fee": "0.10" }
→ 200 { "status", "reservation_id", "reserved_amount", "actual_cost", "refunded_amount", "message" }

POST /billing/<org>/refund    { "reservation_id": "res_…", "reason": "operation_cancelled", "partial_usage": { … } }
```
**Send the inputs, not a cost** on commit: when `started_at`/`stopped_at`/`hourly_rate` are present, billing prices them and ignores any `actual_usage.cost`; a commit that sends only `actual_usage.cost` still works but is deprecated (billing logs `commit_caller_supplied_cost_DEPRECATED`). Unused reservation is refunded automatically on commit. Reservations expire after 24 hours in production (`expires_at` tells you); a commit on an expired one is `404 Reservation not found or expired`. Reserve is rate-limited per org (`429 Reserve rate limit exceeded (60/min/org).`).

**4. Late settlement.** When the job outlived its reservation: `POST /billing/<org>/settle { "settlement_key": "<the reservation id>", "started_at", "stopped_at", "hourly_rate", "allocation_fee" }`. The key **must** be the reservation id when there was one, or you can double-charge. Replies: `200` with `status: settled` or `already_accounted` (replay has `replayed: true`): retire the event. A `409` means not eligible or not yours: **never infer anything from a 409**; look at the books. Omitting `hourly_rate` prices the settlement at zero and alerts.

**5. Read the ledger.**
```
GET /billing/<org>/balance                          → balance, credit_balance, subscription_credit, reserved_balance, available_balance, currency, source
GET /billing/<org>/transactions?start_date&end_date&limit&offset
GET /billing/<org>/reservations?reservation_status=active
GET /billing/usage/<org>/summary?period=day&group_by=tool_id
GET /billing/usage/<org>/records?user_id&tool_id&limit
```
`available_balance = balance + credit_balance + subscription_credit − reserved_balance` is the only number that means "can spend". `source: cache|database` tells you how fresh it is. The account is **created on first contact** (`GET /balance` never 404s); do not call `POST /billing/{org}/accounts` unless you need non-default limits, and never with a non-zero `initial_balance` for your own org (`403 an organization cannot issue value to itself`).

**6. Or let the library do it (Go, paid mode).** With `"billing": {"enable_paid": true}` and a durable outbox, `q.Spend` on priced resources is pushed to billing (`POST /billing/usage/{org}/`, `POST /billing/{org}/settle`) by a drain loop. The chain it refuses to start without: a durable outbox store (`"outbox": {"store": "ddb"}` with AWS credentials, which creates the `ab0t_quota_outbox` table, or a Redis you have confirmed durable with `outbox.redis_durability_confirmed`), a settlement publisher (since v0.2.0, with no `outbox.sns_topic_arn`, `Setup` sends settlements to billing over HTTPS for you; or `outbox.sns_topic_arn`, or `Options.SettlementPublisher` in code), and `BILLING_SERVICE_URL` with `BILLING_SERVICE_API_KEY` (SOP 03 step 3). The refusal reads `quota.Setup: enable_paid but the billing chain is SEVERED — …` and ends `or set outbox.allow_ephemeral=true to start with billing DISABLED (dev only)`; on v0.1.10 it adds why paid mode is on and `pass Options.EnablePaid=&false` for a service that does not meter yet (SOP 05 step 4).

What the drain loop does with an event it cannot settle normally changed in v0.1.10 (nothing for you to change; watch the alerts after upgrading): a money event with no `reservation_id` is voided and alerted (`no_settlement_key`) instead of being settled under a blank key that billing would treat as already seen; a `401`, `403` or route `404` from billing (a rotated key, a permission change, a wrong base URL) keeps the event pending and retried, logged as `lifecycle_settle_RETRY`, instead of voiding it; a finished event without `stopped_at` is priced up to when it entered the outbox, not up to settle time.

**7. Your price list reaches billing (ab0t-quota-go v0.3.0, ab0t-quota 0.7.1).** When `quota-config.json` declares `pricing.products` (the per-hour and allocation prices the library's meter charges) and the service runs in paid mode with its billing key (step 6), the library sends those prices to billing once per start (`PUT /billing/price-list/{service_name}`), in the background: start-up never waits; a billing outage is retried (30 s, 60 s, 120 s, then every 300 s); a billing without the route answers `404` once and is not retried; nothing else changes. Prices that break the meter's rules (missing, more than 6 decimal places, a zero hourly rate) are never published, and the log says why. Check: Go `q.Capabilities().PriceList` → `published(sha256:…)` (or `retrying(attempt N)`, `unsupported(404: …)`, `refused(<status>)`, `not_published(invalid pricing — see the log)`, `off(<why>)`); Python `/quota/capabilities` → `price_list`, and the log line `price list published service=<name> version=sha256:…`. The same prices give the same `version` from either library. To keep your prices out of billing: `"billing_integration": {"price_list": false}`. The usage events the meter sends now also name your service (`metadata.service`) next to `product` / `variant`.

**`refused(403: …)`: billing has not bound your service name yet.** Billing accepts a price list only from the service account bound to that service name. From 0.7.3 / v0.3.2 the capability says so: `refused(403: billing has not bound this service name to your account yet — not a key problem; run authsetup status and send its price-list request to ab0t support; retrying every 6h)`. Changing keys or permissions will not fix it. Today's path (authsetup 0.5.31):
- Claim the name when you connect billing, with the name the library publishes under (`service_name` in your `quota-config.json`): `authsetup --env prod connect billing --as <you> --catalog-service <service_name>`. On a connection you already have it reuses the key and only adds the claim.
- Billing does not take self-serve claims yet, so `connect` prints a request block for ab0t support (`support@ab0t.com`): `Reference: PL-XXXXXXXXXX`, the service name, your service account, its org and the environment. `authsetup --env prod status` prints it again under `BILLING PRICE LIST`. Send that block, from an owner or admin of your organization; nothing else is needed. If `status` shows no such section, you connected without `--catalog-service`: run the line above first.
- In-house services onboarded with `run 07`: declare `"catalog_service_name"` in `clients.d/billing.json` and re-run `run 07`; billing's admin binds it during the run (Ally SOP 11 step 6).

Until then it is harmless: billing's price check only alerts the platform team, nothing you send is refused, and usage is billed at the rates your events send. The library tries a refused list again every 6 hours, up to 28 times (one week); after that the capability reads `refused(403: … gave up after 28 retries — restart the service to try again)`. Once support confirms, the next try publishes (restart to publish at once): the capability reads `published(sha256:…)`. That capability, not `authsetup status`, is the proof: `status` shows what `connect` recorded and does not ask billing again. *On 0.7.2 / v0.3.1 and earlier* the capability reads only `refused(403)`, the log says "check the service's billing key and its permissions" (it is still not your key), and a refused list is never tried again: restart once support confirms. Get this done before billing switches its price check to refuse (below), because from then on a reserve for a product with no published price is refused. (`refused(422)` is different: billing refused the list's content, `PRICE_LIST_INVALID`; fix the price and restart.)

What billing does with it: it checks each reserve that names `metadata.service` and `metadata.product` for a declared price, and each stop's `hourly_rate` / `allocation_fee` for an exact match. At first it only alerts the platform team; nothing you send is refused. When the platform team switches billing to refuse: a reserve for a product with no declared price → `422 PRICE_NOT_DECLARED` ("No price is declared for this product", nothing held); a stop at a different rate → `422 PRICE_MISMATCH`. Events that name no service or product (anything sent before your library upgrade) are never refused. Before that switch: every product you sell is in `pricing.products`, and your emitter sends the declared rate.

**8. Close a hold with the identity that opened it.** Billing records which credential opened each hold (`/reserve`). Commit, refund, settle (when it names a `reservation_id`) and the lifecycle money events may come from that credential, another credential of the same org, or a platform operator. Billing first logs any other caller; when the platform team switches the rule on, it is refused: `403 HOLD_NOT_OPENED_BY_CALLER` ("Only the service that opened this hold may settle or release it"), before any money moves. Check now: if your service reads its billing key from two settings (say one for reserve and one for the lifecycle emitter), make sure both are keys of the same service account. Holds opened before the change are never refused. (Python `engine_mode: "bridge"` only: the customer's own org may not free its own quota slots, `403 BRIDGE_SELF_RELEASE_FORBIDDEN` once switched on; your service's key, from another org, is unaffected.)

## What you'll see

Async usage: `accepted` at once; the ledger row follows (`usage_id`). Reservation lifecycle: `active` → `committed | refunded | expired`. Replays of commit/refund on a finished reservation return the cached `200`, not `409`. The library logs `billing chain complete — drain loop started` or `BILLING DISABLED: billing chain severed (allow_ephemeral=true, DEV)`. While billing is wired, the Go library also sends a heartbeat every 60 s; billing has no heartbeat route, and nothing depends on it. On v0.1.9 that is a recurring `billing heartbeat failed` warning, expected and harmless; v0.1.10 stops after the first `404` with one INFO line, `billing heartbeat: billing serves no heartbeat route — heartbeat stopped (harmless; nothing depends on it)`.

## If it goes wrong

- `403 "Access denied - different organization"` (`details.required: "billing.cross_tenant"`) — your key cannot act for that customer org. SOP 03 step 5. Note the server still names the legacy permission; the concept you are asking for is the provider's `platform`-scope tier.
- `403 "One of permissions required: billing.write.usage, billing.write, billing.admin"` — read-only tier. SOP 03 step 5.
- `409 Duplicate usage request in progress for request_id` / `Duplicate request in progress for idempotency key` — a concurrent twin; wait and retry the same key.
- `409 Prior request did not complete; retry with same request_id` / `Prior commit request did not complete; retry with same reservation_id` — a stranded marker; retry with the **same** key, never a new one.
- `409 Concurrent reservation update conflict; retry request` — optimistic lock; retry.
- `400 Insufficient balance for debit operation` — only when the platform runs billing with negative usage disallowed; show the top-up.
- `422` with `estimated_cost must be positive`, `must be a decimal number`, `exceeds maximum allowed (1,000,000)` — your body.
- `404 Billing account not found` on `/transactions` only — nothing has touched this org yet; a `GET /balance` creates it.
- `429 {"error":"daily_limit_exceeded"}` / `monthly_limit_exceeded` — the account's caps; show `reset_time`.
- Reserve → `402` right after `validate-access` said allowed — a race; treat `reserve` as the gate.
- `400 {"code": "AMOUNT_ABOVE_LIMIT"}` "Reservation amount exceeds the per-reservation maximum" — the hold is above the deployment's per-reservation ceiling ($1,000 by default); split the job or ask the platform team. The number is no longer in the message.
- `403 HOLD_NOT_OPENED_BY_CALLER` — step 8: close the hold with the credential (or org) that opened it.
- `422 PRICE_NOT_DECLARED` / `422 PRICE_MISMATCH` — step 7: add the product to `pricing.products`, or send the declared rate.
- Startup log `price list NOT published` (Python), or `PriceList` `not_published(invalid pricing — see the log)` (Go) — a price breaks the meter's rules; `refused(422)` — billing refused the list (`PRICE_LIST_INVALID`). Fix the price, restart.
- `price_list: refused(403: billing has not bound this service name to your account yet — …)` (Python `/quota/capabilities`) / `PriceList: refused(403: …)` (Go); on 0.7.2 / v0.3.1 plain `refused(403)` with the log line `price list REFUSED by billing … check the service's billing key and its permissions` — billing has not bound your service name; not your key. Step 7: `authsetup status`, send support the request block, then wait for the next 6-hourly try or restart. Harmless until then. `… gave up after 28 retries …`: restart once the name is bound.

## Coming

- **A self-serve metering tier** carrying `billing.write.usage` for your customers' orgs (scope model). *Today:* SOP 03 step 5.
- **Price-list publishing you can switch on yourself** (billing taking the claim `connect --catalog-service` makes, with no support request). *Today:* step 7: `connect` prints the request block, ab0t support binds the name, and the library's 6-hourly retry publishes.
- **Bounded cross-customer grant on billing** (payment already has `payment.cross_org.{org_id}`). *Today:* the capability is not yet limited to the orgs you serve, so keep your own `org_id`-from-token rule (SOP 12).
- **Durable async usage without SQS** on the billing side (today, without a queue, "accepted" usage is processed in-process). *Today:* prefer reserve/commit for anything that must not be lost, or confirm your billing deployment has the queue.
- **A client SDK for billing** (balance widgets, typed calls). *Today:* REST, or the quota library's typed client in paid mode.
- **Spend from `subscription_credit` draining in order on every deployment.** *Today:* confirm with the platform team that billing's commit spend-order change is live before you rely on refills.

## Next

SOP 12, multi-tenant correctness.
