# 03 · Get your billing and payment keys

**What this is for.** Your service needs its own scoped keys to call billing (record usage, read balances, reserve funds) and payment (checkout, portal, subscriptions) **on behalf of your customers**. This SOP gets you connected, tells you honestly what the self-serve tier does and does not allow today, and hands the `authsetup` details to Ally's SOPs.

**Before you start.** `authsetup` installed (Ally SOP 03). Your service name for `--as` (`invoicer`). Decide the environment: `dev` first. `authsetup` defaults to **prod**; write `--env` on every command.

## Steps

**1. See the two providers.**
```sh
authsetup --env dev providers
```
Both billing and payment publish three tiers. Read them carefully:

| tier | default | what it grants |
|---|---|---|
| Read-Only Consumers | yes (zero-touch) | billing: `billing.read`, `.read.accounts`, `.read.reservations`, `.read.transactions`, `.read.usage`, `.read.reports`, `.read.financial_reports`. payment: `payment.read` and every `payment.read.*` |
| Standard Consumers | no | reads only, despite the description saying "read + write" |
| Cross-Tenant (invite) | no, `privileged_ack` | only the cross-customer capability itself |

**No published tier grants a write.** Recording usage needs `billing.write.usage`; reserving needs `billing.write.reservations`; committing needs `billing.write.transactions`; a checkout needs `payment.write`. And acting on a *customer's* org needs the cross-customer capability on top. See *Coming*.

**2. Connect to both, same identity, preview first.**
```sh
authsetup --env dev connect billing --as invoicer --dry-run
authsetup --env dev connect billing --as invoicer
authsetup --env dev connect payment --as invoicer
```
Use the same `--as` for both so they sit under one identity. If your `quota-config.json` declares prices (`pricing.products`), connect billing with `--catalog-service <your service_name>` as well (authsetup 0.5.31; on an existing connection it reuses the key and only adds the claim): it asks billing to accept your price list from this account and prints the request to send ab0t support (SOP 11 step 7). Each prints the two env vars it expects you to set and the file holding the key (`~/.authmesh/invoicer/billing-consumer.dev.json`, `payment-consumer.dev.json`, field `.api_key.key`). The key value is never printed.

**3. Wire the keys the way the quota library reads them.** These are the names `connect` prints, and both libraries (Go from v0.2.0, Python from 0.7.0) read them first:
```
BILLING_SERVICE_URL=https://billing.service.ab0t.com
BILLING_SERVICE_API_KEY=<read .api_key.key from ~/.authmesh/invoicer/billing-consumer.dev.json>
PAYMENT_SERVICE_URL=https://payment.service.ab0t.com
PAYMENT_SERVICE_API_KEY=<read .api_key.key from ~/.authmesh/invoicer/payment-consumer.dev.json>
```
Python: the two URLs default to these production addresses, so set only the two keys. Go: set all four (it has no default URL; with none, billing is off). Off production `connect` leaves the URL empty on purpose (`# BILLING_SERVICE_URL: not published for this environment — ask the provider for its URL`): ask the provider for its non-production address. (authsetup 0.5.30 also printed a line saying the Go library "reads instead" `AB0T_QUOTA_BILLING_URL`; 0.5.31 no longer does, and that is the old name.) Older names still work but log one deprecation warning: Go `AB0T_QUOTA_BILLING_URL/_TOKEN`, `AB0T_QUOTA_PAYMENT_URL/_TOKEN`; Python `AB0T_MESH_BILLING_*`, `AB0T_MESH_PAYMENT_*`. The shared last fallbacks (`AB0T_QUOTA_SERVICE_TOKEN` in Go, `AB0T_MESH_API_KEY` in Python) are used only when the specific key is unset; billing's key is not valid at payment and vice versa, so set both specific keys. In Go, a token beginning `ab0t_sk_` is sent as `X-API-Key`; anything else as a bearer. The Python library's checkout, portal and Stripe routes also need `AB0T_CONSUMER_ORG_ID` (SOP 05).

**4. Prove each key.**
```sh
authsetup --env dev status --verify
```
Both rows turn `● LIVE` when the provider accepts the key. (`/health` on billing and payment is public: a `200` there says the service is up, not that your key works.) A real read, as your own org: `GET /billing/<your org id>/balance` with `X-API-Key` returns `balance`, `credit_balance`, `subscription_credit`, `reserved_balance`, `available_balance`; the same call without the header is a `401`.

**5. Ask for the gateway tier.** Tell the provider (platform team, `platform-team@ab0t.com`) your consumer account email (printed by `connect`) and what you do: *"invoicer records usage and starts checkouts for its customers' orgs"*. Name the writes you need: `billing.write.usage` (metering), `billing.write.reservations` + `billing.write.transactions` (reserve/commit), `billing.write.refunds` (release), `payment.write` (checkout, subscriptions, setup intents). Do not ask for `billing.admin` or `payment.admin` unless you administer plans yourself. If your `quota-config.json` will declare prices (`pricing.products`), send ab0t support the price-list request block `connect --catalog-service` printed (`authsetup --env <env> status` prints it again; SOP 11 step 7). Once they upgrade your account, re-run `connect` (it adopts the account and re-mints if the tier changed), or they hand you the key.

## What you'll see

`connect`: `registered consumer account invoicer-billing-…@mesh-consumers.ab0t.com in billing-api-consumers`, `minted scoped key <id> for tier "Read-Only Consumers" (7 perms)`, then the env wiring. `status` shows two rows, `◐ WIRED` until `--verify` promotes them to `● LIVE`.

## If it goes wrong

- `provider "billing" did not grant every permission tier "Standard Consumers" requests`: you asked for a non-default tier; connect on the default, then step 5.
- `403 {"error":"PERMISSION_DENIED","message":"One of permissions required: billing.write.usage, …"}` on your first usage record: expected on the read-only tier. Step 5.
- `403 … "Access denied - different organization"` (billing) or `"Access denied to organization data"` (payment) when the path org is a customer's: your key lacks the cross-customer capability. Step 5.
- `401` from billing with a key that works at payment: wrong token for the wrong provider. Keys are per provider.
- Anything `authsetup` itself says: Ally SOP 16.

## Coming

- **A metering tier you can join without asking** (writes scoped to your customers' orgs), approved into your sub-org by the provider's own admin under the scope model, instead of today's read-only default plus a manual upgrade. *Today:* step 5.
- **The "Standard Consumers" tier actually carrying writes**, or being renamed. *Today:* it is reads only.
- **Tier names free of legacy cross-customer wording.** *Today:* "Cross-Tenant (invite)".
- **Publishing your price list without a support step.** Billing must bind your service name to your service account before it accepts your price list (SOP 11 step 7). *Today:* `connect billing --catalog-service <name>` prints the request; ab0t support binds it.

## Next

SOP 04, describe your tiers and resources.
