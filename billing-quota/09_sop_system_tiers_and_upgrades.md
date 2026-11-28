# 09 · Tiers and upgrades

**What this is for.** Where a customer's tier comes from at request time, how to shape the ladder, how an upgrade or downgrade reaches your limits, and how to move one customer by hand.

**Before you start.** SOP 04's `tiers[]`. Tokens issued by ab0t's auth carry no tier claim (Ally SOP 06 covers the token), so on the mesh the tier comes from billing. Your billing key needs the cross-customer capability to read a customer's tier (SOP 03 step 5).

## Steps

**1. Shape the ladder.** Four rungs is the usual: `free` (gate quantity, not features; cap the monthly cost), a low paid tier, a high paid tier, `enterprise` (unlimited or custom; it should feel about five times the rung below). `sort_order` must increase with rank; it is what decides whether a change is a downgrade. A limit of `0` means "not available on this tier"; `null` means unlimited.

**2. Pick the tier source (`tier_provider`).**

| type | how the tier is found | when |
|---|---|---|
| `mesh` | asks billing (`GET /billing/{org}/tier`, your billing key) | **the mesh path: billing holds the tier your customers paid for.** Python: the default, wired for you. Go: wired from v0.3.2 (below) |
| `jwt` | reads claim `jwt_claim_key` from the bearer token (default claim name `org_tier` in both; with no `jwt_claim_key` the old Go default `tier` is read after it, when it names one of your tiers); no signature check; missing claim → `default_tier` | only when your own login layer adds a tier claim. ab0t tokens have none: every customer would get `default_tier`, paying or not |
| `static` | `mapping` of **user id** → tier; else `default_tier` | tests, internal tools |

A failed lookup (billing down, or a `403` because your key lacks the cross-customer capability) serves the last known good tier, else `default_tier`, and never caches that fallback; sustained lookup failure raises an ERROR-level `tier_lookup_failing_sustained` signal. So a missing capability looks like "every customer is on free": prove one paying test org resolves to its paid tier before you launch (SOP 19).

*Go v0.3.2* reads billing's tier for each org the same way, with your billing key: set `BILLING_SERVICE_URL=https://billing.service.ab0t.com` and `BILLING_SERVICE_API_KEY` (config: `"tier_provider": {"type": "mesh", "default_tier": "free"}`). With neither set it starts anyway and warns `tier_provider "mesh" cannot reach billing (…): every customer resolves to default_tier "free", paying or not` (also in `WhyOff["tier_provider"]`); Python 0.7.3 warns the same way when `mesh` has no billing key. *On Go v0.3.1* `mesh` had no lookup, so every customer got `default_tier`: upgrade to v0.3.2, and remove the hand-installed `q.Engine.SetProvider(…MeshProvider…)` lookup from an earlier version of this page.

`mesh` caches each answer 60 s in both libraries when `cache_ttl_seconds` is unset; set it (30–300) to change that, or for `jwt` / `static`.

**3. Know how an upgrade arrives** (SOP 08): payment maps the paid price to a tier id and sets it in billing with `PUT /billing/{org}/tier`. Your library sees it within the cache time (`cache_ttl_seconds`, 60 s by default for `mesh`). Tell customers "within a few minutes", not "instantly", unless you force a re-login after checkout.

**4. Move one customer by hand** (support, a sales deal, a fix). Preferred path, with a key that holds `billing.write.tier` (or `billing.admin`) and the cross-customer capability:
```
PUT https://billing.service.ab0t.com/billing/<customer org id>/tier     X-API-Key: <billing key>
{ "tier_id": "pro", "reason": "enterprise pilot, ticket 1234" }
GET https://billing.service.ab0t.com/billing/<customer org id>/tier/history
```
`GET …/tier/history` needs `billing.admin`; without it, keep your own record of the moves you make (rule 14 in SOP 18). Billing accepts any `tier_id` and logs `quota_tier_set_outside_known_set` when it does not recognise it; your `quota-config.json` is the policy. Setting the same tier twice is a no-op. An org cannot set its own tier (`is_not_self_funding`): the call must come from your service identity, not the customer's.

**5. Per-user caps inside an org.** `per_user_limit` on a limit object, or tier-level `default_per_user_fraction` (`ceil(limit × fraction)`, floored at 1). Denials then say `per_user_exceeded`. Always pass both ids from `Identity`.

**6. Trials.** Set `trial_period_days` on the payment plan (SOP 07); the subscription starts `trialing` and the tier sync treats it like `active`. There is no separate trial tier mechanism in the quota config.

## What you'll see

`X-Quota-Tier: pro` on every allowed request; `429` bodies name the tier; `GET /billing/{org}/tier` returns `{tier_id, …}`; `/tier/limits` returns the limits billing knows (which may be a subset of yours).

## If it goes wrong

- `X-Quota-Tier: free` for a paying customer: check `GET /billing/{org}/tier` first; it tells you which side is wrong. Billing says `pro`: your tier source does not read billing (`jwt` on ab0t tokens; Go `mesh` before v0.3.2, or with no billing URL and key; your key lacks the cross-customer capability, logged as `mesh tier fetch … status=403` in Python or `tier_fetch_failed_no_last_known_good_using_default` in Go), or the cache is warm (≤ its TTL). Billing says `free`: payment never mapped the price (SOP 08 step 2).
- `429 reason: tier_not_in_config`: billing or the JWT says a tier (`"starter"`) that your `tiers[]` does not list. Add it or fix the map. Shadow mode does not soften this.
- `mesh provider: no Lookup wired (call SetLookup at startup)` (Go): you chose `mesh` with no `default_tier`, and billing is not wired (v0.3.2) or the library is older; set the billing URL and key (step 2), or upgrade. With a `default_tier` and no billing, Go gives everyone that tier and says so at start-up.
- `doctor --money --live --org <a paying org> --expect-tier <its tier>` (SOP 19, check M4) answers "which tier does this org really resolve to" in one command.
- `PUT /tier` → `403`: your key lacks `billing.write.tier` or the cross-customer capability, or you called it as the customer's own org.
- Downgrade did not reset credit: the old tier's `reset_on_downgrade` is `false` (or omitted, on Go before v0.3.0), or the new tier's `sort_order` is not strictly lower, or billing's `subscription_credit_source_tier` differs from the old tier (`409 Reset rejected: source tier mismatch`, kept on purpose).

## Coming

- **Tier inheritance from a parent org to its workspaces.** *Today:* tiers are per org; workspace-per-user products set each workspace's tier.
- **Price → tier mapping in your hands** (plan metadata / `billing_integration.stripe_price_to_tier`). *Today:* payment's `QUOTA_PLAN_TIER_MAP` via the platform team.
- **`quotactl tier set <org> <tier> --reason`** instead of a raw `PUT`. *Today:* step 4.
- **Richer trials** (card-less trials with auto-convert). *Today:* `trial_period_days` on the plan.

## Next

SOP 10, credits, grants and auth events.
