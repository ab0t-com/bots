# 04 · Describe your tiers and resources (`quota-config.json`)

**What this is for.** The one file the quota library reads at start-up: what you count, how, the limits per tier, where the tier comes from, where counters live, and whether you are enforcing yet. Both the Go and the Python library read this file format, but a few values are accepted by only one of them; those are marked below, and the sample on this page loads in both.

**Before you start.** SOP 01 read. A list of the two or three things you actually want to limit. Your tier names. Whether a customer's tier is in their JWT, in the mesh (billing), or fixed.

## Steps

**1. Start from the example** in the Go library repository, `examples/basic/quota-config.json`. Put yours at `./quota-config.json` (the library also looks at `/etc/ab0t/quota-config.json`, or wherever `QUOTA_CONFIG_PATH` points).

**2. Name your service and your resources.** Acme's `invoicer`:
```json
{
  "$schema": "https://ab0t.com/quota-config.schema.json",
  "service_name": "invoicer",
  "engine_mode": "local",
  "resources": [
    { "service": "invoicer", "resource_key": "invoicer.api.requests", "display_name": "API requests",
      "counter_type": "rate", "window_seconds": 60, "unit": "requests" },
    { "service": "invoicer", "resource_key": "invoicer.invoices", "display_name": "Invoices created",
      "counter_type": "accumulator", "reset_period": "monthly", "unit": "invoices" },
    { "service": "invoicer", "resource_key": "invoicer.seats", "display_name": "Active seats",
      "counter_type": "gauge", "unit": "seats" }
  ],
```
Three counter types: **rate** needs `window_seconds`; **accumulator** needs `reset_period` (`hourly`, `daily`, `weekly`, `monthly`; any other value means the counter never resets, so a monthly cap becomes a lifetime cap); **gauge** goes up on acquire and down on release. `resource_bundles` lets one name cover several keys (`"invoice_create": ["invoicer.api.requests", "invoicer.invoices"]`).

**3. Name your tiers and limits.**
```json
  "tiers": [
    { "tier_id": "free", "display_name": "Free", "sort_order": 1,
      "limits": { "invoicer.api.requests": 60, "invoicer.invoices": 20, "invoicer.seats": 1 },
      "upgrade_url": "https://invoicer.acme.example/upgrade" },
    { "tier_id": "pro", "display_name": "Pro", "sort_order": 2, "billing_model": "subscription_with_credits",
      "price": { "amount_per_period": "29.00", "currency": "USD", "period": "month" },
      "credit_grant": { "trigger": "subscription_invoice_paid", "amount_per_period": "10.00", "currency": "USD",
                        "lifecycle": "use_it_or_lose_it", "destination": "subscription_credit",
                        "reset_on_downgrade": true, "reset_on_upgrade": false, "dedup": "per_org_per_tier" },
      "limits": { "invoicer.api.requests": { "limit": 600, "warning_threshold": 0.8, "critical_threshold": 0.95, "burst_allowance": 60 },
                  "invoicer.invoices": 500, "invoicer.seats": 10 } },
    { "tier_id": "enterprise", "display_name": "Enterprise", "sort_order": 3,
      "limits": { "invoicer.api.requests": null, "invoicer.invoices": null, "invoicer.seats": null } }
  ],
```
- A limit is a number, `null` (unlimited), or an object with `limit`, `warning_threshold` (0.80), `critical_threshold` (0.95), `burst_allowance`, `per_user_limit`.
- `billing_model`: **one name set in both libraries** from Python 0.7.3 / Go v0.3.2:

  | value | Python `ab0t-quota` 0.7.3 | Go `ab0t-quota-go` v0.3.2 |
  |---|---|---|
  | `capacity_only` (limits only; the default when omitted), `consumption_only`, `subscription_unlock_only`, `subscription_with_credits` | yes | yes |
  | `free_tier`, `enterprise` (another name for `capacity_only`), `metered_billing` (for `metered`) | yes, with a startup warning naming the canonical name | yes, with the same warning |
  | experimental `metered`, `seat_based`, `subscription_with_overage`, `one_time_purchase` | refused unless `AB0T_QUOTA_ALLOW_EXPERIMENTAL_BILLING_MODELS=true` | `metered_billing`, `one_time_purchase` refused without it; the other three start as limits only with a warning (refused from Go's next minor) |
  | any other name | refused, naming every accepted name | warned (`unknown billing_model`); runs as limits only |

  Prefer the canonical names; on older releases (Python 0.7.2 refused `free_tier` / `enterprise`; Go v0.3.1 warned `capacity_only` as unknown) leave `billing_model` out on free and enterprise tiers, as the sample does. `subscription_with_credits` requires a `price` and a `credit_grant` whose trigger is `subscription_invoice_paid`; `consumption_only` forbids a price; `subscription_unlock_only` forbids a credit grant. Python also refuses a `subscription_unlock_only` tier without a price and a `consumption_only` tier whose grant is triggered by a paid invoice; Go does not, so write a file that passes both. Declaring `subscription_with_credits` does not by itself make anyone apply the plan credit: who does, per runtime, is in SOP 08 step 6.
- `credit_grant`: `trigger` (`signup`, `subscription_invoice_paid`, `scheduled_period_start`, `manual`, `webhook_admin`), `amount_per_period` (> 0), `lifecycle` (`use_it_or_lose_it` default, `rollover_capped` + `rollover_max_periods`, `persistent`; `rollover_unlimited` is Python-only), `destination` (`subscription_credit` default, `credit_balance`; `balance` is Python-only), `dedup` (`per_user_per_tier` default, `per_org_per_tier`, `per_user_global`, `per_org_global`). Write `reset_on_downgrade` and `reset_on_upgrade` explicitly. Left out, `reset_on_upgrade` is `false`, and `reset_on_downgrade` is `true` (Python always; Go since v0.3.0, which loaded it as `false` before) with a startup warning naming the tier; the Go runtime does not act on it either way (SOP 08 step 6). Only `trigger: "signup"` is granted on auth events (v0.1.10; v0.1.9 granted any trigger there, see SOP 10 step 1). **`scheduled_period_start` is accepted by both libraries but nothing grants it**: a monthly free refill declared that way never arrives; from 0.7.3 / v0.3.2 both say so at start-up (`… is accepted but neither library fires it yet — this grant is never given …`; see *Coming*). Always write the trigger: Go treats a missing one as `signup` (with a warning); Python requires it and refuses the file without it. For a sign-up gift on the free tier, `"credit_grant": {"trigger": "signup", "amount_per_period": "5.00", "destination": "credit_balance", "lifecycle": "persistent", "dedup": "per_user_per_tier", "reset_on_downgrade": false, "reset_on_upgrade": false}` (SOP 10).

**4. Say where the tier comes from.**
```json
  "tier_provider": { "type": "mesh", "default_tier": "free" },
```
The tier a customer paid for is stored in **billing** (payment sets it, SOP 08). Tokens issued by ab0t's auth carry **no tier claim**, so on the mesh the tier must come from billing:
- **Python:** `mesh` is the default (used when `tier_provider` is omitted). It reads `GET /billing/{org}/tier` with your billing key. For a *customer's* org that read needs the cross-customer capability (SOP 03 step 5); without it every customer gets `default_tier`, paying or not. `cache_ttl_seconds` defaults to 60.
- **Go v0.3.2:** `mesh` reads billing the same way, with `BILLING_SERVICE_URL=https://billing.service.ab0t.com` and `BILLING_SERVICE_API_KEY`; `cache_ttl_seconds` defaults to 60 for it. Without the billing URL and key it warns at start-up and every customer gets `default_tier`. On v0.3.1 `mesh` had no lookup at all: upgrade (SOP 09 step 2).
- `jwt` reads a claim from the bearer token (no signature check; your auth middleware already validated it). Use it only when your own login layer adds a tier claim; ab0t tokens have none, so every customer would be on `default_tier`. The default claim name is `org_tier` in both from 0.7.3 / v0.3.2 (Go v0.3.1 read `tier`; both now read `tier` after `org_tier` when it names one of your tiers). From those releases both warn at start-up that ab0t tokens carry no tier claim.
- `static` maps **user ids** to tiers (`"mapping": {"usr_…": "pro"}`), good for tests.
`cache_ttl_seconds` keeps the last known good tier if a lookup fails.

**5. Say where counters live, and whether you enforce.**
```json
  "storage": { "redis_url": "${QUOTA_REDIS_URL:-redis://localhost:6399/0}", "connect_retry_seconds": 30 },
  "enforcement": { "enabled": true, "shadow_mode": true, "global_kill_switch": false },
  "alerts": { "enabled": true, "webhook_url": "https://ops.acme.example/hooks/quota", "cooldown_seconds": 3600 },
  "billing": { "enable_paid": false },
  "outbox": { "allow_ephemeral": true }
}
```
- `storage.redis_url` is **required**; the library refuses to start without it. `"memory://"` is allowed in Go for a single process in development (Python refuses it). Only `${QUOTA_*}` names are expanded inside the file.
- **Write `enforcement.enabled`.** Left out, it is `true`, so limits are enforced (Python always; Go since v0.3.0), and startup warns `enforcement.enabled is not set: the default is now true …`. On Go before v0.3.0 a missing key meant nothing is ever denied (`reason: enforcement_disabled`). Start with `shadow_mode: true` (SOP 06).
- Two optional blocks: `"billing_integration": {"price_list": false}` keeps your `pricing.products` out of billing (SOP 11 step 7); `"auth_events": {"grant_on_member_joined": true}` gives the sign-up gift to people who join with an account they already have (SOP 10). `auth_events` accepts only that one boolean key; anything else is refused at start-up.
- `billing.enable_paid` and the `outbox` are for when usage must reach billing (SOP 11). Until then `allow_ephemeral: true` lets the service start with billing off even if `BILLING_SERVICE_URL` is set, but `q.Healthy()` then reports not healthy, and **this block must never reach production** (billing is off with it); the cleaner switch is `Options.EnablePaid=&false` in code (SOP 05 step 4), which keeps the service healthy. This day-one config declares no DynamoDB: anything that names it (`storage.dynamodb_table`, `outbox.store: "ddb"`, `outbox.ddb_table`) makes the library create its tables in your AWS account at start-up, so add it only when you turn on paid mode (SOP 11 step 6).

**6. Check it.** There is no offline validator command (see *Coming*). The library validates at start-up and refuses with a named error; the fastest check is the CLI's smoke run, which **does connect** to the declared Redis (and would create DynamoDB tables if you declared them):
```sh
quotactl capabilities --config ./quota-config.json
```
For the money side, `quotactl doctor --money --config ./quota-config.json` (v0.3.2; Python `python -m ab0t_quota doctor --money`) grades the file without connecting to anything (SOP 19). Read the capabilities report: `enforcement`, `billing`, `payment`, `credit_grant`, `auth_events_signed`, each with a `WhyOff` reason. On v0.1.10 also read `ConfigWarnings` (the same lines are logged at start-up as `quota config: …`): enforcement off, an accumulator `reset_period` that never resets, a tier limit for a resource that does not exist, an unknown `billing_model`, `credit_grant.trigger`, `dedup`, `lifecycle` or `destination`; from v0.3.2 also an alias `billing_model`, `scheduled_period_start`, and a tier source that cannot work (`jwt` on ab0t tokens, `mesh` with no billing). They are warnings only; nothing refuses to start because of them.

## What you'll see

Validation errors, in the library's words, as `quota.Setup: validate config: …` or `quota.Setup: load config: …`:
- `config: no config file found (set QUOTA_CONFIG_PATH or place quota-config.json in CWD)`
- `config: tiers[] is required` · `config: duplicate tier_id "pro"` · `config: duplicate resource_key "…"`
- `resource "invoicer.api.requests": window_seconds required for rate counters` · `resource "…": reset_period required for accumulator counters` · `resource "…": unknown counter_type "meter"`
- `tier "pro": billing_model "subscription_with_credits" requires price` · `tier "pro": billing_model "subscription_with_credits" requires credit_grant with trigger "subscription_invoice_paid"` · `tier "free": billing_model "consumption_only" forbids price`
- `tier "pro": credit_grant.amount_per_period must be > 0` · `credit_grant.rollover_max_periods required when lifecycle is "rollover_capped"`
- `quota.Setup: tier provider: tier_provider.type required (jwt | mesh | static)` · `quota.Setup: tier provider: tier_provider.type unknown: "billing"`
- `ab0t-quota-go config error [QUOTA-CFG-001] — Redis counter store URL is not declared.` (set `storage.redis_url` or `QUOTA_REDIS_URL`)
- `config: engine_mode "bridge" is out of scope for v0.1.0` (bridge is Python-only; the message still names v0.1.0 in v0.1.9 and v0.1.10)
- `config: keyspace v2 keys carry a service segment — declare service_name before storage.keyspace_version=2 or keyspace_dual_write`

## If it goes wrong

- A `billing_model` typo: Python refuses the file, naming every accepted name; Go does not refuse it (only the cross-field rules fire). Silent on v0.1.9; warned at boot from v0.1.10 (`quota config: tier "…": unknown billing_model …`). Spell them from the list above.
- `reset_period`, `dedup`, `trigger`, `lifecycle` and `destination` values are not refused either; a typo is used verbatim (a misspelt `reset_period` never resets). Silent on v0.1.9; warned at boot on v0.1.10. Copy them exactly.
- A tier limit for a `resource_key` that is not in `resources[]` is never enforced. Silent on v0.1.9; warned at boot on v0.1.10.
- Unknown nested keys are ignored, so a misplaced `"shadow_mode"` outside `enforcement` does nothing. Keep the nesting shown.
- `storage.redis_key_prefix` must be `"quota"` or absent; anything else is refused at start-up (it would fork the keyspace from the Python runtime).

## Coming

- **An offline `quotactl validate`** (no Redis, no DynamoDB) that prints the errors above. *Today:* `capabilities`, which connects, or start the service.
- **Enumerated `billing_model`, `reset_period`, `dedup`, `trigger` values** refused on typo in Go. *Today:* warned at boot from v0.1.10 (not refused); silent on v0.1.9. Python refuses an unknown `billing_model`.
- **The same cross-field `billing_model` rules in both libraries.** *Today:* the names are shared (step 3); write a file that passes Python's stricter rules.
- **`scheduled_period_start` grants that actually fire.** *Today:* none. For a monthly allowance, use a monthly `accumulator` limit (step 2) instead of dollars, or grant by hand (SOP 10 step 6).
- **A published JSON schema at the `$schema` URL and a `quota-config.example.json` in the Go repo.** *Today:* the Python repo's `quota-config-schema.json` and `quota-config.example.json`.

## Next

SOP 05, wire the library.
