# 19 · The money safety checklist

**What this is for.** Eight checks that catch the money mistakes nobody would otherwise notice: a promised gift that never arrives, paying customers on free limits, usage that never reaches billing, a price list billing never accepted. From Python 0.7.3 / Go v0.3.2 one command runs all eight (step 0); each check below also says how to see it by hand. Run all eight before you charge anyone (SOP 06's acceptance list includes this page), again before every production change that touches money, and once in each environment.

**Before you start.** SOPs 03–05 done in the environment you check. Your service running there. `quotactl` (Go) or access to your service's `/quota/capabilities` (Python). Your billing key, and for check 3 the admin token you used for `subscribe-events` (SOP 10 step 3). One test customer org that has paid for a plan (a test checkout, SOP 07), and one test sign-up you can make by hand.

## Steps

**0. Run them as one command.**
```sh
quotactl doctor --money --config ./quota-config.json --live --org <paying test org> --expect-tier pro           # Go v0.3.2
python -m ab0t_quota doctor --money --config ./quota-config.json --service-url https://invoicer.dev.acme.example \
  --live --org <paying test org> --expect-tier pro                                                             # Python 0.7.3
```
One line per check, M1 to M8 (the numbers below), graded `good`, `info`, `attention`, `risk` or `not_checked`, each with its fix. Without `--live` (and, in Python, `--service-url`) it contacts nothing and reads only your config and environment. `--live` makes read-only requests: auth's subscription for your receiver (needs `AB0T_AUTH_AUTH_URL=https://auth.service.ab0t.com`, `AB0T_AUTH_ADMIN_TOKEN`, `AB0T_AUTH_WEBHOOK_PUBLIC_URL`) and billing's tier for `--org`. What it cannot see is `not_checked`, never `good`: the Go CLI cannot see the price list or the handler ledger (they live in your service; call `q.MoneyChecklist(ctx, extra)` from an admin route for those), and check 7 is billing's setting, so it is always `not_checked` with the advice. `--json` for a machine view; `--fail-on-risk` exits `1` on any `risk` (for CI); `--environment prod|staging|dev` when `AB0T_ENVIRONMENT` is not set. Read every line that is not `good`, then do the matching check below by hand where it says `not_checked`.

**1. Paid mode is on wherever prices are declared.** If `quota-config.json` declares `pricing.products` or you charge for usage, billing must be wired.
- Go: `quotactl capabilities --config ./quota-config.json | jq '{BillingStatus, Billing, WhyOff}'` → `BillingStatus` starts `ON (chain complete`. `OFF (paid disabled)` means `Options.EnablePaid=&false` is still in your code (SOP 05 step 4): nothing priced reaches billing.
- Python: `GET /quota/capabilities` on your running service → `paid` reads `ON (billing key set)` and `billing` starts `ON` (0.7.3). `paid: OFF — …` / `OFF (enable_paid=False)` names the cause: usage does not reach billing (0.7.2: only the start-up log says `skipping paid-tier wiring`).

**2. The price list shows `published`.** Only if you declare `pricing.products`.
- Go: expose `q.Capabilities().PriceList` in your health endpoint (SOP 13 step 2) and read it on the running service (`quotactl capabilities` does not publish, so it always shows `off(smoke run …)`).
- Python: `GET /quota/capabilities` → `price_list`.
- Expect `published(sha256:…)`. `refused(403: billing has not bound this service name to your account yet — not a key problem; run authsetup status and send its price-list request to ab0t support; retrying every 6h)`: send ab0t support the request block `authsetup status` prints (SOP 11 step 7); the library retries every 6 hours. `refused(422)`: fix the price.

**3. The gift events are ones auth delivers, and a test event arrived.**
```sh
curl -s -H "Authorization: Bearer $AB0T_AUTH_ADMIN_TOKEN" https://auth.service.ab0t.com/events/subscriptions \
  | jq '.items[] | {subscription_id, name, event_types}'
```
Expect `auth.user.registered` (plus `org.member.added` if `grant_on_member_joined` is on), and no `org.created` / `user.org_assigned`. Your library must listen to it too: Go v0.3.2 or later, Python 0.7.3 or later with paid mode on (SOP 10 step 2); the capability says so (Go `CreditGrant: true`, `CreditGrantEvents`; Python `credit_grant: on(auth.user.registered; …)`). Then make one real sign-up and read the deliveries:
```sh
curl -s -H "Authorization: Bearer $AB0T_AUTH_ADMIN_TOKEN" https://auth.service.ab0t.com/events/subscriptions/<subscription_id>/deliveries \
  | jq '.items[] | {event_type, status, last_error}'
```
Expect `auth.user.registered` with `status: "delivered"`, and the gift in `GET /billing/<new org>/balance`. No delivery at all: ask support whether webhook delivery is on in this environment. (Dev: `https://auth.dev.ab0t.com`.)

**4. A paying org resolves to its paid tier.**
```sh
curl -s -H "X-API-Key: $BILLING_SERVICE_API_KEY" https://billing.service.ab0t.com/billing/<paying test org>/tier | jq .tier_id
```
Expect the paid tier (`"pro"`). Then send one request to your API as a user of that org: the response header `X-Quota-Tier` must say the same. If billing says `pro` and your header says `free`: your tier source does not read billing (SOP 09 step 2: `jwt` on ab0t tokens, Go `mesh` before v0.3.2 or without the billing URL and key, or a key without the cross-customer capability).

**5. `billing_model` and the credit values are valid for this runtime.**
- Go: `quotactl capabilities --config ./quota-config.json | jq .ConfigWarnings` → no line with `unknown billing_model`, `is experimental`, `unknown credit_grant.lifecycle`, `unknown credit_grant.destination` or `scheduled_period_start`. An alias line (`is another name for …`) is harmless.
- Python: the service starts (Python refuses unknown values at start-up) and logs no `scheduled_period_start` warning.
- A file used by both libraries: canonical `billing_model` names (on releases before 0.7.3 / v0.3.2, none on free and enterprise tiers); no `rollover_unlimited` or `balance` (SOP 04 step 3).
- A tier that promises a plan credit (`subscription_with_credits`) or a monthly refill (`scheduled_period_start`, never fired): read SOP 08 step 6 and SOP 04 step 3 and confirm your environment really applies it before you advertise it.

**6. No development-only switches in the production config or code.**
```sh
jq '.outbox.allow_ephemeral // false' quota-config.json          # must be false
grep -rn "EnablePaid" --include=*.go .                           # Go: no &false on the production path
grep -rn "enable_paid=False" --include=*.py .                    # Python: only where you really do not bill
```
`allow_ephemeral: true` starts the service with billing off; `EnablePaid=&false` / `enable_paid=False` sends nothing priced to billing.

**7. A chosen negative-balance policy.** By default billing records usage even when a prepaid balance cannot cover it: the balance goes negative and the platform is alerted; your customer is not stopped. Decide, and write the decision down:
- accept it and collect the debt later (watch `GET /billing/<org>/balance`: a negative `available_balance` is debt); or
- refuse before expensive work: `POST /billing/<org>/validate-access` or `reserve` first (SOP 11 steps 2–3), and stop when they answer `402`.

**8. An alert on failed grants.** A credit grant billing keeps refusing ends as `failed_permanent` in the library's ledger, and nothing alerts you by itself. Set up the alert from SOP 13 step 5 (Go `q.LedgerStore.QueryByStatus`, Python `python -m ab0t_quota events --status failed_permanent`), then prove it once: the same command shows no rows after your test sign-up in check 3.

## What you'll see

`doctor --money` shows `good` or `info` on every line it could check. All eight passing: `BillingStatus` / `billing` on; `published(sha256:…)`; a subscription listing `auth.user.registered` and a `delivered` row for your test sign-up; the paid tier in billing and in `X-Quota-Tier`; no `unknown …` config warnings; `false` and no stray paid-off switches; a written negative-balance decision; an empty `failed_permanent` list and a working alert.

## If it goes wrong

- Check 1 fails in Go with `OFF (paid disabled)`: remove `EnablePaid: &paidOff` (SOP 05 step 4). In Python with `paid: OFF — …`: set what it names, usually `BILLING_SERVICE_API_KEY` (SOP 03 step 3).
- Check 2 `refused(403: …)`: SOP 11 step 7 (`authsetup status`, then the request block to ab0t support). Harmless while billing's price check only alerts; get it fixed before that changes.
- Check 3: subscription lists the wrong events → replace it once: Go `quotactl subscribe-events --config quota-config.json --rotate-secret`, then backfill the gap (SOP 10 steps 3 and 7); the library does not listen to `auth.user.registered` → upgrade (SOP 10 step 2); right events but no delivery row → ask support whether webhook delivery is on; a delivery `failed` / `dead` with `last_error` → your receiver (`401` is the secret, `404` the mount path; SOP 17).
- Check 4: SOP 17 "Paid but still on free".
- Check 7 has no answer yet: until you decide, assume balances can go negative.
- `401`/`403` on the `curl` lines: the admin token expired (15 minutes) or lacks `events.read`; the billing key lacks the cross-customer capability (SOP 03 step 5).

## Coming

- **A test-event round trip from `doctor --money`** (send a signed test event to your receiver and see it land). *Today:* check 3's real test sign-up.
- **Check 7 and the Go price list / ledger from the CLI.** *Today:* check 7 is billing's setting (decide it by hand); Go reads the rest in-process with `q.MoneyChecklist`.
- **A library alert on a gift that failed for good.** *Today:* check 8's alert of your own.
- **A way to see whether webhook delivery is on in an environment** without asking. *Today:* check 3's test sign-up; ask support if nothing arrives.

## Next

SOP 06 step 4 (the acceptance list includes this page), then SOP 13 to keep watching it in production.
