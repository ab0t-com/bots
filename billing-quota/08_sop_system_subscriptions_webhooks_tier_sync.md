# 08 · Subscriptions, webhooks, and how a payment becomes a tier

**What this is for.** What happens after the customer pays: Stripe tells payment, payment sets the customer's tier in billing (and credits billing; what exactly it credits is in step 6), your quota library picks up the new limits. Also how you read subscription state, and what you must (and must not) build for webhooks.

**Before you start.** SOP 07 working on a test checkout. Your plan ids. The platform team's contact (one coordination step below is theirs today).

## The chain (nothing here is yours to code)
```
Stripe ──Stripe-Signature──▶ payment POST /webhooks/stripe
   customer.subscription.created/updated/deleted ─▶ payment resolves price → tier ─▶ billing PUT /billing/{org}/tier
   invoice.paid / invoice.payment_succeeded       ─▶ by default: payment credits the AMOUNT PAID to billing's cash balance
                                                     (not your declared plan credit; step 6)
   checkout.session.completed (mode=payment)      ─▶ payment credits billing balance (top-up)
   subscription deleted / expired                 ─▶ tier set to "free"
   subscription unpaid (Stripe's retries ended)  ─▶ "free" once billing's unpaid rule is on (step 6)
your quota library ─▶ reads the tier from billing GET /billing/{org}/tier (SOP 09 step 2) ─▶ new limits
```

## Steps

**1. Register the webhook with Stripe, once.** Two accepted shapes; pick one:
- **Direct**: point Stripe at `https://payment.service.ab0t.com/webhooks/stripe` (the platform team holds the signing secret). Simplest; nothing runs in your service.
- **Through your service**: expose `POST /api/webhooks/stripe`, read the raw body and the `Stripe-Signature` header, forward both unchanged to payment's `/webhooks/stripe`, return payment's status. A forwarder you write yourself must not act on the events, only pass them on. The Python library ships such a route that also **does** act (it applies the plan credit, then forwards); it is set up with the platform team (step 6). The Go library has no such route.
Events to subscribe: `checkout.session.completed`, `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.paid`, `invoice.payment_failed` (plus `payment_intent.succeeded`, `payment_intent.payment_failed`, `charge.refunded`, `charge.dispute.*`). Stripe expects a `2xx` within 20 s; payment de-duplicates on `event.id` (`"Webhook already processed"`) and retries pending rows.

**2. Make sure your plan maps to a tier.** Payment maps a Stripe price to a tier id using a map on **payment's side** (`QUOTA_PLAN_TIER_MAP`, JSON price-id → tier-id; the built-in default only knows `price_starter_*`/`price_pro_*`/`price_enterprise_*`). Give the platform team your real `price_id`s and the `tier_id`s from your `quota-config.json`. An unmapped price leaves the tier **unchanged**, logs an error, and files a reconciliation item; the customer paid and sees no upgrade. See *Coming*.

**3. Read subscription state when you need it.**
```
GET https://payment.service.ab0t.com/subscriptions/<customer org id>?status=active&include_plan_details=true
→ { "subscriptions": [{ "subscription_id", "plan_id", "price_id", "status", "current_period_end",
                        "cancel_at_period_end", "trial_end", "next_billing_date" }], "total", "has_more" }
```
Statuses: `active`, `trialing`, `paused`, `past_due`, `canceled`, `incomplete`, `incomplete_expired`, `unpaid`. `active` with `cancel_at_period_end: true` is a normal customer who will leave at renewal. Payment sends **no** outbound webhooks to you; poll, or read the tier from billing.

**4. Read the tier your library will use.**
```
GET https://billing.service.ab0t.com/billing/<customer org id>/tier          X-API-Key: <billing key>
GET https://billing.service.ab0t.com/billing/<customer org id>/tier/limits
```
This is the tier your customers paid for; tokens issued by ab0t's auth carry no tier claim, so read it from here (SOP 09 step 2). With `cache_ttl_seconds: 300` the library may serve the old tier for up to five minutes.

**5. Let customers cancel or change plan in the portal** (SOP 07 step 5). If you must do it server-side: `DELETE /subscriptions/<org>/<subscription_id>` (default `at_period_end=true`; returns `Subscription will be canceled at the end of the current billing period`), `PUT /subscriptions/<org>/<subscription_id>` with a new `price_id`, pause/resume endpoints. All need `payment.write`.

**6. Plan credit and downgrades: what actually happens, per runtime.** A `subscription_with_credits` tier declares a plan credit (`credit_grant` with `trigger: "subscription_invoice_paid"`, for example $10 a month on a $29 Pro). Declaring it does not apply it. Who does:
- **Payment's default** (Stripe's events go to payment directly): payment credits the **amount the customer paid** for each subscription invoice to the org's **cash `balance`**, not the plan credit you declared, and nothing is reset on a downgrade. For that Pro customer: $29 of spendable balance every month on top of the Pro limits. This setting belongs to the platform, not to you; **ask support which way your environment runs before you promise customers a plan credit**.
- **The Python library's Stripe route** (`POST /api/webhooks/stripe`, mounted by `setup_quota` when paid mode has its keys and `AB0T_CONSUMER_ORG_ID`; needs `AB0T_QUOTA_STRIPE_WEBHOOK_SECRET`): when Stripe's events are pointed at it, it applies your declared plan credit into `subscription_credit` (idempotency key `invoice:<invoice_id>:credit_grant`), resets it on a downgrade when the old tier has `reset_on_downgrade: true` (`POST /billing/{org}/reset-subscription-credit` with `expected_source_tier`), then forwards the event to payment. Pointing Stripe at it, and switching payment's own invoice credit off so one invoice is not credited twice, are done by the platform team; ask support, never wire it alone.
- **The Go library (v0.3.2):** no Stripe route. It reads `subscription_invoice_paid` and `reset_on_downgrade` from the config, but nothing acts on them. Until it does, payment's default applies to a Go service: do not advertise a plan credit; describe paid tiers as `subscription_unlock_only` (limits only, with a `price`).

A reset whose source tier does not match is refused on purpose (`409 Reset rejected: source tier mismatch`) so an enterprise org with several subscriptions keeps its credit. `sort_order` decides what counts as a downgrade: the new tier must be strictly lower.

**An unpaid renewal.** When Stripe's own retries for a renewal end, payment asks billing to move the org to `free` with the reason `subscription_unpaid`. Billing first only logs that: it answers `409 TIER_DOWNGRADE_REFUSED` and the customer keeps the paid tier, unpaid. When the platform team switches the rule on, the org moves to Free and the unspent plan credit of the unpaid period is forfeited (one `subscription_credit_reset` ledger row of that amount); the customer's own cash and promotional credit do not move, and a repeated update changes nothing. Send the customer the downgrade notice you already send on a cancellation (the tier change reaches you like any other).

## What you'll see

Within seconds of a test checkout: `GET /subscriptions/<org>` shows `trialing` or `active`; `GET /billing/<org>/tier` shows the mapped tier. `GET /billing/<org>/balance` shows either `balance` up by the amount paid (payment's default, step 6) or, with the Python Stripe route set up, `subscription_credit` equal to the grant with `subscription_credit_source` = the invoice id and `subscription_credit_source_tier` = the tier. Which one you see tells you which path your environment runs. Cancellation sets the tier to `free`.

## If it goes wrong

Walk the chain in order:
1. Stripe shows the event delivered with a `2xx`? If not, the URL or the secret on payment's side.
2. Payment logs the tier sync? A `tier_resolution_unresolved` reconciliation item means step 2 above (unmapped price).
3. `GET /billing/<org>/tier` changed? If not, payment could not reach billing (`tier_sync_failed`); it is non-fatal and reconciled later; ask the platform team.
4. Your service still on the old tier? The provider cache (≤ `cache_ttl_seconds`), or your tier source does not read billing at all: `jwt` on ab0t tokens (no claim), Go `mesh` before v0.3.2 or without the billing URL and key, or `mesh` without the cross-customer capability (SOP 09 step 2).
5. `subscription_credit` still 0 after `invoice.paid`, but `balance` went up by the amount paid? That is payment's default (step 6), not a fault. Still 0 with the Python Stripe route set up? The subscription was created outside the checkout endpoint without `metadata.org_id`, or the tier is not `subscription_with_credits` with trigger `subscription_invoice_paid`.
- `GET /subscriptions/<org>` → `403 "Access denied to organization data"`: your key lacks the cross-customer capability for that org.

## Coming

- **Plan credit the same way in both libraries, without a platform switch.** *Today:* step 6: payment's default credits the amount paid as cash; plan credit only through the Python route set up with support; Go none.
- **Tier mapping owned by you** (plan metadata or your `quota-config.json`'s `billing_integration.stripe_price_to_tier`) instead of a map on payment's side. *Today:* step 2 with the platform team.
- **Cancellation policy in your config** (which tier a cancelled customer lands on). *Today:* hard-coded `free`.
- **Outbound webhooks from payment to your service** (subscription changed, payment failed) with retries. Endpoint-registration routes exist but deliver nothing yet. *Today:* poll, or read the tier from billing.
- **`GET /billing/{org}/tier` on the self-serve tier.** *Today:* `billing.read` is in the default tier, but reading a *customer's* org still needs the cross-customer capability.

## Next

SOP 09, tiers and upgrades in your config; SOP 10, credits and sign-up grants.
