---
name: quota-paid-tier-onboarding
description: >-
  Go from "customers see a pricing page" to "a customer pays and gets the new limits" on the ab0t
  mesh: plans and prices in payment, the checkout and portal routes, how a Stripe payment becomes a
  tier in billing and new limits in your quota library, what a paid subscription invoice credits
  (and when a plan credit is really applied), the price-to-tier map, and the end-to-end test. Use when adding paid tiers, an
  upgrade button, "paid but still on free", or wiring the payment → billing → quota chain. Routes to
  billing-quota SOPs 07, 08 and 09.
---

# Paid tiers, end to end

## What this is

The chain that turns a card payment into higher limits, with nothing for you to code in the middle:
payment handles Stripe and tells billing the customer's new tier, and your quota library reads the
tier from billing on its next lookup. What a paid invoice credits depends on your environment: by
default payment credits the **amount paid** as cash `balance`, not your declared plan credit; a plan
credit in `subscription_credit` comes only through the Python library's Stripe route, set up with
support; the Go library has none (SOP 08 step 6).

## The picture

```
pricing page ─► checkout (payment, Stripe) ─► customer pays
   Stripe ─► payment: price → tier ─► billing PUT /billing/<org>/tier
           └─ invoice paid ─► by default: the amount paid into billing balance (cash)
                              with the Python Stripe route (set up with support): your plan credit into subscription_credit
your quota library ─► tier from billing (`mesh`; within its cache time) ─► new limits
                      (ab0t tokens carry no tier claim; Go reads billing from v0.3.2, SOP 09 step 2)
```

## Do this (the default path)

1. Tiers in `quota-config.json`, with `billing_model` (one name set from Python 0.7.3 / Go v0.3.2;
   the cross-field rules still differ, SOP 04 step 3) and,
   for a bundled allowance, a `credit_grant` with `trigger: "subscription_invoice_paid"` (SOP 04).
   Before you advertise that allowance, ask support how your environment applies it (SOP 08 step 6).
2. Product, plan (with `metadata.tier_id`) and price in payment, dollars, lower-case enums (SOP 07).
3. Give support your real `price_id`s and the `tier_id`s they map to: payment's price → tier map is
   what turns a payment into a tier (SOP 08 step 2). Do this before the first sale.
4. Proxy routes and buttons (SOP 07 step 7; skill `billing-payment-integration`).
5. Test on dev with `4242 4242 4242 4242`: checkout → subscription `active`/`trialing` →
   `GET /billing/<org>/tier` shows the tier → your responses carry `X-Quota-Tier: pro` (SOP 08).

## What your customers notice

An upgrade that takes effect "within a few minutes" (the tier cache), a credit in the balance after
each paid invoice (by default the amount paid, as cash; your plan credit only on the Python Stripe
route), and on cancellation a return to `free` at the end of the period.

## Common mistakes (and what you will see)

| mistake | what you see | fix |
|---|---|---|
| price not in payment's price → tier map | customer paid, tier unchanged; a `tier_resolution_unresolved` reconciliation item | send the mapping to support (SOP 08 step 2) |
| tier id in billing that your config lacks | `429 reason: tier_not_in_config` | add the tier or fix the map |
| tier source does not read billing (`jwt` on ab0t tokens, Go v0.3.1 `mesh`, Go `mesh` without `BILLING_SERVICE_URL` / `BILLING_SERVICE_API_KEY`, a key without the cross-customer capability) | `X-Quota-Tier: free` for a payer while `GET /billing/<org>/tier` says `pro` | `mesh`; in Go, v0.3.2 with the billing URL and key (SOP 09 step 2) |
| expecting the plan credit on payment's default | `balance` up by the amount paid, `subscription_credit` 0 | that is the default; plan credit needs the Python Stripe route set up with support (SOP 08 step 6) |
| subscription created outside checkout | no credit at all (no `metadata.org_id`) | start subscriptions through SOP 07 step 3 |

## Check it worked

The SOP 08 chain walk: Stripe delivered `2xx` → billing tier changed → your service shows the new
tier. Then the money safety checklist (SOP 19, check 4: a paying org resolves to its paid tier; or
`doctor --money --live --org <org> --expect-tier pro`, check M4). Stuck at a step you cannot see: send the org id, subscription id and time to
`platform-team@ab0t.com`.

SOPs: [07 plans, checkout, portal](../../07_sop_system_plans_prices_checkout_portal.md) ·
[08 subscriptions, webhooks, tier sync](../../08_sop_system_subscriptions_webhooks_tier_sync.md) ·
[09 tiers and upgrades](../../09_sop_system_tiers_and_upgrades.md).
