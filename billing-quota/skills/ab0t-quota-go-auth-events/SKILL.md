---
name: ab0t-quota-go-auth-events
description: >-
  Receive signed auth events (auth.user.registered, org.member.added, org.member.removed,
  auth.user.login, auth.agent.suspended) in a Go service with ab0t-quota-go and act on
  them exactly once: mount q.WebhookHandler correctly, give sign-up credit with a CreditGranter
  (the built-in quota.BillingCreditGranter from v0.1.10; from v0.3.2 the default handler listens on
  auth.user.registered), write your own handler with authevents.OnAuthEvent and authevents.Idempotent,
  subscribe with quotactl subscribe-events --config quota-config.json, verify the HMAC, rotate the
  shared secret. Use when wiring sign-up credit, debugging "every event 401 / 404 / ignored", "credit
  granted twice", "credit not granted", "no sign-up gift ever arrives", or old org.created /
  user.org_assigned wiring. Verified against v0.3.2 (and v0.1.9 / v0.1.10 / v0.3.1 where marked); the
  step-by-step is billing-quota SOP 10.
---

# Auth events and sign-up credit

## What this is

When someone signs up on your login page, auth sends your service a signed event. The library
verifies it, finds the new customer's tier, and runs your handler once per event and once per
business key, with retries and a record of every attempt. The common use is a sign-up gift paid into
the customer's billing balance.

## The picture

```
auth ──POST <your public URL>/api/quotas/_webhooks/auth  (X-Event-Signature: sha256=<hmac of raw body>)──►
   your mux "/api/quotas/" ─► http.StripPrefix("/api/quotas", q.WebhookHandler())     (both versions)
     or "/api/quotas/_webhooks/auth" ─► q.WebhookHandler()                              (v0.1.10 only)
       ├─ HMAC check with AB0T_AUTH_WEBHOOK_SECRET (+ _PREVIOUS, v0.1.10) ─ fail ─► 401 {"detail":"invalid signature"}
       ├─ handlers for event_type? none ─► 200 {"status":"ignored"}
       └─ run each (delivery dedup on event_id, business dedup on your key, retry, ledger row)
             └─ sign-up handler on auth.user.registered (Setup registers it, v0.3.2)
                   → tier → tier's credit_grant (trigger "signup" only) → GrantCredit → billing
```
Auth delivers only `auth.user.registered`, `auth.user.login`, `org.member.added`, `org.member.removed`
and `auth.agent.suspended`. From v0.3.2 the handler `Setup` registers listens on `auth.user.registered`
(the old `org.created` / `user.org_assigned` stay registered only for replays and backfills; they are
never subscribed to). On v0.3.1 and earlier it listened only to the old names, which never arrive: no
gift was granted, while `Capabilities().CreditGrant` said `true`. Upgrade to v0.3.2 and re-subscribe
once (step 4). From v0.3.2 `CreditGrant` is `false`, with the cause in `WhyOff["credit_grant"]`, when no
gift can arrive (no `AB0T_AUTH_WEBHOOK_SECRET`, or auto-subscribe neither created nor found a
subscription); `CreditGrantEvents` names the events and `CreditGrantSubscription` the subscription
(`subscribed(<id>)` / `pending` / `not verified (…)` / `OFF — …`).

## Do this (the default path)

1. Put a `credit_grant` with `trigger: "signup"` on the tier (SOP 04/10). Only that trigger grants
   on auth events in v0.1.10; v0.1.9 grants any tier's `credit_grant` there (a paid tier's refill
   included), so on v0.1.9 your granter must skip other triggers.
2. Pass a `CreditGranter` to `quota.Setup`, with `EnablePaid: &paidOff` (`paidOff := false`) while
   the service does not meter into billing.
   - v0.1.10 and later: `CreditGranter: quota.BillingCreditGranter(nil)` (uses `BILLING_SERVICE_URL` /
     `BILLING_SERVICE_API_KEY`, the old `AB0T_QUOTA_BILLING_URL` / `_TOKEN` with a warning; a
     `credit_balance`/`persistent` grant goes to promotional credit, any other bucket to
     `apply-credit-grant`; the billing idempotency key is `user:{user}:initial_credit:{tier}` by
     default). `q.Billing.GrantCredit` also grants for real here (`OrgID` required). On v0.3.2 there
     is nothing else to register: the default handler listens on `auth.user.registered`.
   - v0.3.1: the default handler listens only to names auth never delivers. Upgrade to v0.3.2. If you
     registered your own handler on `auth.user.registered` as a v0.3.1 workaround, remove it after the
     upgrade (the gift is once per person per company, so it cannot double up, but one path is clearer).
     If you granted the gift some other way (your own code), stop: the library grants it now.
   - v0.1.9: the ten-line granter that calls billing's `POST /billing/<org>/promotional-credit` and
     returns `nil` when `in.Trigger != "signup"` is in SOP 10 step 2 (compiled against v0.1.9). Do not
     use v0.1.9's typed `q.Billing.GrantCredit`: it posts to a path billing does not serve. Before
     swapping it for the built-in one, read SOP 10 step 2 (the idempotency key shape differs).
3. Mount the receiver. This form works on both versions:
   ```go
   mux.Handle("/api/quotas/", http.StripPrefix("/api/quotas", q.WebhookHandler()))
   ```
   On v0.1.10 `mux.Handle("/api/quotas"+authevents.WebhookPath, q.WebhookHandler())` works too; on
   v0.1.9 it answers every event `404 page not found`.
4. Same secret on both sides, then subscribe once by hand:
   ```sh
   export AB0T_AUTH_WEBHOOK_SECRET=$(openssl rand -hex 32)   # also in your service's environment
   export AB0T_AUTH_AUTH_URL=https://auth.service.ab0t.com AB0T_AUTH_WEBHOOK_PUBLIC_URL=https://<your service>
   export AB0T_AUTH_ADMIN_TOKEN=<token with events.subscribe and events.read>
   quotactl subscribe-events --config quota-config.json --prefix /api --name <service>-credit-grant
   ```
   From v0.3.2 the default events are the ones the gift needs: `auth.user.registered`, plus
   `org.member.added` when the config sets `auth_events.grant_on_member_joined` (`--config`, else
   `$QUOTA_CONFIG_PATH`, else `./quota-config.json`; with none readable it subscribes
   `auth.user.registered` only and says so). `--events` still overrides, with a warning for a
   type auth never delivers. On v0.3.1 the default was `org.created,user.org_assigned`, which auth never
   delivers: there, always pass `--events auth.user.registered`. It prints `subscription_id: <id>`. On
   v0.1.10 and later any failure exits non-zero with the HTTP status and a remedy, and an existing
   subscription with other events or another secret is an error naming `--rotate-secret`. On v0.1.9 it
   exits `0` regardless: an empty id means nothing was registered (read the log line above it).
   **Upgrading from v0.3.1 with a subscription made from the old docs:** run once
   `quotactl subscribe-events --config quota-config.json --rotate-secret` (delete + create), then
   `quotactl backfill` the sign-ups in between.
   `quota.Options{AutoSubscribeAuthEvents: true}` subscribes at boot. From v0.3.2 it asks only for the
   types auth delivers; it leaves an existing subscription alone whatever its events, so an upgrader
   rotates once with the CLI line above. `quotactl doctor --money --live` (check M3) shows what the
   subscription listens to.
5. Rotate the secret (SOP 10 step 7): on v0.1.10 deploy the new secret in `AB0T_AUTH_WEBHOOK_SECRET`
   and the old one in `AB0T_AUTH_WEBHOOK_SECRET_PREVIOUS`, run `quotactl subscribe-events --rotate-secret`,
   backfill the seconds in between, then drop `_PREVIOUS`; on v0.1.9 delete the subscription by hand,
   redeploy, re-subscribe, backfill.

Your own handler, run exactly once per business key (compiled against v0.1.9):
```go
h := authevents.Idempotent(handlerledger.IdempotentConfig{
    Handler: "welcome_email", // stable name; it is part of the ledger key
    Key:     func(e handlerledger.Event) string { return "welcome:" + e.GetUserID() },
    Retry:   handlerledger.DefaultRetry(),
}, func(ctx context.Context, ev handlerledger.Event, hctx *handlerledger.Context) error {
    if done, _ := hctx.AlreadyDone(ctx); done {
        return hctx.Skip("already sent")
    }
    if err := sendWelcome(ctx, ev.GetUserID()); err != nil {
        return err // retried with backoff, then recorded as failed_permanent
    }
    _ = hctx.MarkDone(ctx, "welcome-sent")
    return hctx.Success("welcome-sent")
})
authevents.OnAuthEvent("auth.user.registered", h)
```
`org.member.added` also arrives for service accounts and AI agents (`data.join_method:
"service_account"`), and the library's member-joined gift does not skip them: with
`grant_on_member_joined` on, each one added to the subscribed org can get the gift. Leave it off
there, or handle `org.member.added` yourself and return without granting for `service_account`
joins (SOP 10 step 2).

## What your customers notice

A new customer's balance shows the gift (`credit_balance` up by the amount) moments after sign-up,
once. Replays, retries and duplicate deliveries never pay twice. If billing refuses, they simply do
not get the gift until you fix it and re-send with `quotactl backfill` (new event ids; `quotactl
replay` of an event that already ended `failed_permanent` is a no-op).

## Common mistakes (and what you will see)

| mistake | what you see | fix |
|---|---|---|
| v0.3.1 or earlier, or a subscription to `org.created,user.org_assigned` | no gift ever, no ledger row (v0.3.1: `CreditGrant: true`) | upgrade to v0.3.2, then step 4's `--rotate-secret` re-subscribe; `quotactl doctor --money --live` M3 names what is missing |
| `AB0T_AUTH_WEBHOOK_SECRET` unset (v0.3.2) | `CreditGrant: false`, `WhyOff credit_grant: AB0T_AUTH_WEBHOOK_SECRET not set …` | set it to the subscription's secret |
| right events, a real sign-up, still nothing arrives | no delivery row in auth | ask support whether webhook delivery is on in that environment |
| v0.1.9: receiver mounted at `"/api/quotas"+authevents.WebhookPath` | every event `404 page not found` | `http.StripPrefix` (step 3), or upgrade to v0.1.10 |
| v0.1.9: a paid tier's refill `credit_grant` and no trigger guard | the refill handed out each time someone joins an org on that tier | skip `in.Trigger != "signup"` in your granter, or upgrade to v0.1.10 |
| secret differs from the one the subscription was created with | every event `401 {"detail":"invalid signature"}` | put the original back, or rotate by replacing the subscription (SOP 10 step 7); re-running `subscribe-events` keeps the old one |
| body re-serialised before verifying | `401 invalid signature` | verify the raw bytes (the library does; do not wrap it in a JSON-rewriting proxy) |
| no `CreditGranter` | `200 {"status":"ignored"}`; `WhyOff credit_grant: no CreditGranter supplied; default handler not registered` | pass one |
| a plain `HandlerFunc` doing money work | the work happens twice on redelivery | wrap it in `authevents.Idempotent` |
| a `Key` that is not deterministic | granted twice | build it only from event fields |
| admin token expired (15 min) | v0.1.10: non-zero exit, `HTTP 401` · v0.1.9: `subscription_id:` empty, `create failed err="HTTP 401: …"` | fresh token, re-run |

## Check it worked

```sh
quotactl replay --file one-event.jsonl --target https://<your service>/api/quotas/_webhooks/auth   # secret from AB0T_AUTH_WEBHOOK_SECRET
# → 200 {"status":"ok","ran":1,…}; the customer's balance moves once, not twice
```
Prefer the environment to `--secret` (visible in `ps`). Ledger rows live in your Redis (or DynamoDB
if declared); the standalone `quotactl events` cannot see them (v0.1.10 refuses, v0.1.9 prints
nothing): read them with `q.LedgerStore.QueryByUser` / `QueryByStatus` in your service (SOP 10 Coming), and
alert on new `failed_permanent` rows (SOP 13 step 5). `quotactl doctor --money --live` (v0.3.2) checks
the subscription's events (M3); in-process, `q.MoneyChecklist(ctx, extra)` also sees whether a gift event
arrived. The money safety checklist (SOP 19 check 3) proves the whole path with one real sign-up. Still stuck: send the receiver's response, the event id and your
`capabilities` output (no secrets) to `platform-team@ab0t.com`.

SOPs: [10 credits, grants, auth events](../../10_sop_system_credits_grants_auth_events.md) ·
[05 wire the library](../../05_sop_system_wire_the_library.md) ·
[17 troubleshooting](../../17_sop_system_troubleshooting.md).
