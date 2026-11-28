---
name: ab0t-quota-go-config
description: >-
  Write the quota-config.json that ab0t-quota-go (and the Python ab0t-quota) reads at start-up:
  resources (counter_type rate / accumulator / gauge), tiers and limits, billing_model, price,
  credit_grant (trigger, lifecycle, destination, dedup), tier_provider (jwt / static / mesh),
  storage (redis_url, required), enforcement (enabled, shadow_mode, global_kill_switch), alerts,
  ${QUOTA_*} interpolation. Use when defining free / pro / enterprise tiers, debugging "tier not in
  config", "credit_grant required", "QUOTA-CFG-001", a config the library refuses, or the
  "quota config:" boot warnings, or a file one runtime accepts and the other refuses. Verified
  against v0.3.2 and Python 0.7.3 (v0.1.9 / v0.1.10 / v0.3.1 differences marked); the step-by-step is
  billing-quota SOP 04.
---

# quota-config.json

## What this is

The one file that says what you count, the limit per plan, where a customer's plan comes from,
where counters live and whether you are enforcing yet. The library validates it at start-up and
refuses to run with a named error, so a typo in a cross-field rule never reaches a customer.

## The picture

```
resources[]  what you count      rate (window_seconds) · accumulator (reset_period) · gauge (up/down)
tiers[]      each plan           limits per resource · billing_model · price · credit_grant · upgrade_url
tier_provider where the plan is  mesh (billing: where paid tiers live; both runtimes read it, Go from v0.3.2) · jwt claim (ab0t tokens have none) · static map
storage      where counters live redis_url (required) — "memory://" for one dev process
enforcement  are we blocking?    enabled · shadow_mode · global_kill_switch
```

## Do this (the smallest config that starts)

```json
{
  "service_name": "invoicer",
  "resources": [
    { "service": "invoicer", "resource_key": "invoicer.invoices", "counter_type": "accumulator", "reset_period": "monthly" }
  ],
  "tiers": [
    { "tier_id": "free", "display_name": "Free", "sort_order": 1, "limits": { "invoicer.invoices": 20 } }
  ],
  "tier_provider": { "type": "mesh", "default_tier": "free" },
  "storage": { "redis_url": "${QUOTA_REDIS_URL:-memory://}" },
  "enforcement": { "enabled": true, "shadow_mode": true }
}
```
This boots in Go as written (with `memory://` for one dev process; set `QUOTA_REDIS_URL` for
anything else; Python refuses `memory://`). With `BILLING_SERVICE_URL=https://billing.service.ab0t.com`
and `BILLING_SERVICE_API_KEY` set, Go v0.3.2 reads each org's tier from billing (SOP 09 step 2);
without them, or on v0.3.1 (which never wired `mesh`: upgrade), everyone gets `free`. ab0t tokens
carry no tier claim, so `jwt` would not help. The full Acme config, with three tiers, a priced Pro tier and its monthly credit, is
SOP 04.

Rules the library enforces (and what it does not):
- `tiers[]` is required; `tier_id` and `resource_key` must be unique; a `resource_bundles` entry must
  name known resources.
- `rate` needs `window_seconds`; `accumulator` needs `reset_period` (`hourly`, `daily`, `weekly`,
  `monthly`; any other value means the counter never resets); `counter_type` must be one of the three.
- A limit is a number, `null` (unlimited) or `{limit, warning_threshold, critical_threshold,
  burst_allowance, per_user_limit}`; a tier-level `default_per_user_fraction` derives per-user caps.
- `billing_model`: `subscription_with_credits` needs a `price` and a `credit_grant` with
  `trigger: "subscription_invoice_paid"`; `subscription_unlock_only` forbids a `credit_grant`;
  `consumption_only` forbids a `price`. One name set in both runtimes (v0.3.2 / Python 0.7.3):
  `capacity_only` (limits only; the same as leaving it out), `consumption_only`,
  `subscription_with_credits`, `subscription_unlock_only`; experimental (no runtime in either
  library) `metered`, `seat_based`, `subscription_with_overage`, `one_time_purchase`. The old Go names
  `free_tier` / `enterprise` (→ `capacity_only`) and `metered_billing` (→ `metered`) still load in
  both, with a startup warning naming the canonical name: write the canonical one. Python refuses
  every experimental name without `AB0T_QUOTA_ALLOW_EXPERIMENTAL_BILLING_MODELS=true`; Go refuses
  `metered_billing` and `one_time_purchase` without it, and boots `metered`, `seat_based` and
  `subscription_with_overage` as limits only with a warning (refused from its next minor). The
  cross-field rules still differ: Python also requires a `price` on `subscription_unlock_only` and
  refuses a `subscription_invoice_paid` grant on `consumption_only`; Go does not. On v0.3.1 / 0.7.2
  the two name sets differed (Python refused `free_tier` / `enterprise`; Go called `capacity_only`
  unknown). Go does not refuse other values. On v0.1.10 and later an unknown `billing_model`, `reset_period`,
  `trigger`, `dedup`, `lifecycle` or `destination`, a limit naming no resource, and enforcement off
  are logged at boot as `quota config: …` (also `Capabilities.ConfigWarnings`); v0.1.9 is silent.
- `credit_grant`: `trigger` (`signup`, `subscription_invoice_paid`, `scheduled_period_start`,
  `manual`, `webhook_admin`), `amount_per_period` > 0, `currency` (default `USD`), `lifecycle`
  (`use_it_or_lose_it` default, `rollover_capped` + `rollover_max_periods`, `persistent`),
  `destination` (`subscription_credit` default, `credit_balance`), `dedup` (`per_user_per_tier`
  default, `per_org_per_tier`, `per_user_global`, `per_org_global`), `reset_on_downgrade` /
  `reset_on_upgrade` (write them; omitted, `reset_on_upgrade` is `false` and `reset_on_downgrade` is
  `true` from v0.3.0, `false` before, with a startup warning). The Go runtime reads
  `reset_on_downgrade` and `subscription_invoice_paid` but acts on neither (no Stripe route; SOP 08
  step 6), and `scheduled_period_start` is never granted by either runtime (both warn at start-up
  from v0.3.2 / 0.7.3; replace it). Only `trigger: "signup"`
  is granted on auth events (v0.1.10; v0.1.9 granted any tier's grant there, SOP 10). Always write
  the trigger: Go treats a missing one as `signup`, Python refuses the file. `rollover_unlimited` and
  destination `balance` are Python-only.
- Legacy `initial_credit: "10.00"` on a tier becomes a `signup` grant with `lifecycle: persistent`
  and `destination: credit_balance`. Write `credit_grant` instead; never both.
- `storage.redis_key_prefix` must be `"quota"` or absent.
- Only `${QUOTA_*}` names are expanded (`${QUOTA_REDIS_URL:-default}`); other `${…}` get the default.
- Unknown top-level keys are kept and ignored; keys starting with `$` are dropped. A misplaced key
  (`shadow_mode` outside `enforcement`) silently does nothing: keep the nesting.
- Naming DynamoDB anywhere (`storage.dynamodb_table`, `outbox.store: "ddb"`, `outbox.ddb_table`)
  makes start-up create the library's tables in your AWS account; leave it out until paid mode.

## What your customers notice

`upgrade_url` and `display_name` are what they see in a `429`. `warning_threshold` /
`critical_threshold` decide when your app gets `X-Quota-Warning` to show "you are close". A limit of
`0` means "not on this plan"; `null` means unlimited.

## Common mistakes (and what you will see)

| mistake | what you see |
|---|---|
| `enforcement.enabled` left out | from v0.3.0: limits ENFORCED, startup warns `enforcement.enabled is not set: the default is now true …`; before v0.3.0: nothing is ever denied, `X-Quota-Reason: enforcement_disabled` (v0.1.10 warns at boot) |
| `auth_events` with any key but `grant_on_member_joined`, or a non-boolean | refused at start-up (v0.3.0; SOP 10) |
| a `reset_period` typo (`"month"`) | the accumulator never resets: a monthly cap becomes a lifetime cap (v0.1.10 warns at boot; v0.1.9 silent) |
| config path in `AB0T_QUOTA_CONFIG_PATH` | ignored on both versions (v0.1.10 warns); the variable is `QUOTA_CONFIG_PATH` |
| a paid tier without its grant | `tier "pro": billing_model "subscription_with_credits" requires credit_grant with trigger "subscription_invoice_paid"` |
| rate without a window | `resource "…": window_seconds required for rate counters` |
| accumulator without a period | `resource "…": reset_period required for accumulator counters` |
| `rollover_capped` alone | `tier "…": credit_grant.rollover_max_periods required when lifecycle is "rollover_capped"` |
| a tier the JWT names but the file lacks | requests denied with `reason: tier_not_in_config` (even in shadow) |
| `tier_provider.type: "mesh"` with no billing wired (v0.3.2), or on v0.3.1 | v0.3.2: startup warning `tier_provider "mesh" cannot reach billing …` and every customer on `default_tier`; v0.3.1 (no lookup): every customer on `default_tier`, or without one `mesh provider: no Lookup wired (call SetLookup at startup)`. Set `BILLING_SERVICE_URL` / `BILLING_SERVICE_API_KEY`; upgrade to v0.3.2 (SOP 09 step 2) |
| `jwt` on ab0t-issued tokens | every customer on `default_tier`, paying or not (no tier claim exists); v0.3.2 warns at start-up. The default claim is `org_tier` in both (Go read `tier` before v0.3.2 and still reads it when no `jwt_claim_key` is set) |
| `free_tier` / `enterprise` in a file the Python library also loads | 0.7.3 / v0.3.2: loads, with a warning naming `capacity_only`; Python 0.7.2 refuses to start |

## Check it worked

```sh
quotactl capabilities --config ./quota-config.json   # loads it exactly as Setup does; connects to Redis
```
There is no offline validator yet; this (or starting the service) is the check. On v0.1.10 read
its `ConfigWarnings` too. `quotactl doctor --money --config ./quota-config.json` (v0.3.2, contacts
nothing) grades the money parts: billing models for this runtime, the gift's events, paid mode. Still stuck: send the
error line and the file (no secrets) to `platform-team@ab0t.com`.

SOPs: [04 describe tiers and resources](../../04_sop_system_describe_tiers_and_resources.md) ·
[09 tiers and upgrades](../../09_sop_system_tiers_and_upgrades.md) ·
[10 credits](../../10_sop_system_credits_grants_auth_events.md) ·
[14 changing things safely](../../14_sop_system_changing_things_safely.md).
