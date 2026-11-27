# 16 · Migrations and upgrades

**What this is for.** Moving the quota library forward without surprises, moving from the Python runtime to the Go one (or running both), keeping up with billing and payment API changes, and the counter keyspace migration.

**Before you start.** A clean build and a passing test suite. The library's `CHANGELOG.md` open. A staging environment.

## Steps

**A. Upgrade `ab0t-quota-go`.**
1. The version is the git tag only; there is no version file. `go list -m github.com/ab0t-com/ab0t-quota-go` shows yours; the repository's tags show the latest (v0.3.0 at writing; v0.2.0 is the release before it).
2. **Read every CHANGELOG entry between you and the target before touching `go.mod`.** The project is pre-1.0 and has shipped action-required changes as patch versions (v0.1.5 says so itself). Known action-required notes:
   - v0.1.4: paid mode needs a durable outbox (DynamoDB, or Redis you confirm durable), `outbox.sns_topic_arn`, no custom Redis prefix, Redis confirmed non-clustered.
   - v0.1.5: an undeclared counter store refuses to start (`QUOTA-CFG-001`); a declared-but-unreachable Redis retries then refuses instead of degrading to memory; invented AWS regions removed (`QUOTA-CFG-009/010`); the generic `AUTH_SERVICE_URL` fallback removed; a `redis_password` vs URL-password conflict warns.
   - v0.1.7: recount-before-deny is type-aware (gauge fails open, meter keeps the deny); observed usage is org-total only.
   - v0.1.8–0.1.9: last-known-good tier moved to Redis (cross-runtime), sustained tier-lookup failure signal.
   - v0.1.10: no exported API removed or changed, but fixed bugs change behaviour you could notice. Only `credit_grant.trigger: "signup"` grants on auth events (a paid tier's refill is no longer handed out on join, SOP 10 step 1); `quotactl subscribe-events`, `replay` and `backfill` exit non-zero on failure and `events` / `delete-user` refuse, so check scripts and CI that ignored the exit code; `replay` / `backfill` read the secret from `AB0T_AUTH_WEBHOOK_SECRET` (drop `--secret "$…"` from scripts); `billing.Client.GrantCredit` now really grants; settlements refused with `401`/`403` are retried instead of voided; threshold-alert cooldown is per org; DynamoDB handler-ledger tables created by v0.1.9 need two indexes added (SOP 15 step 5); boot logs `quota config: …` warnings (SOP 04 step 6). The release ships a migration kit: `migrations/v0.1.9-to-v0.1.10/MIGRATION.md` and a read-only checker, `migrate-check.sh`, that lists every site in your code, config and scripts to review.
   - v0.2.0 (BREAKING minor; no exported symbol changed): an unresolved tier is refused (`503`, `reason: tier_unresolved`) instead of admitted with no limit — opt out with `"enforcement": {"allow_unknown_tier": true}`; with billing wired, a durable outbox and no `outbox.sns_topic_arn`, `Setup` now starts and sends lifecycle events to billing over HTTPS; the billing/payment env names `BILLING_SERVICE_URL`, `BILLING_SERVICE_API_KEY`, `PAYMENT_SERVICE_URL`, `PAYMENT_SERVICE_API_KEY` come first (the `AB0T_QUOTA_*` names still work, with one warning). Kit: `migrations/v0.1.12-to-v0.2.0/`.
   - v0.3.0 (MINOR; your code compiles unchanged; **one default changed**): a `quota-config.json` that **omits `enforcement.enabled` now runs ENFORCED** (before v0.3.0 the Go library loaded it as `false`: every request allowed), and a `credit_grant` that omits `reset_on_downgrade` now loads it as `true`. Both now match the Python library. Each omitted key is named in a startup warning (`enforcement.enabled is not set: the default is now true …`, `tier "<id>": credit_grant.reset_on_downgrade is not set …`, also in `Capabilities().ConfigWarnings`). To keep the old behaviour write `"enforcement": {"enabled": false}` and `"reset_on_downgrade": false`; to accept the new one write `true` (silences the warning). A `Config` built in Go code keeps the values you give it. Also new: your `pricing.products` are sent to billing once per start (SOP 11 step 7; off with `"billing_integration": {"price_list": false}`); an opt-in sign-up gift for people who join with an account they already have, and the default gift lands on the person's own workspace when the event names it (SOP 10). Kit: `migrations/v0.2.0-to-v0.3.0/` — its checker flags every config file that omits either key (rule `DEFAULTS`) and lists the files that will publish a price list and the code that builds its own gift handler or granter; mark a reviewed site `quotago:v0.3.0-reviewed`.
3. `go get github.com/ab0t-com/ab0t-quota-go@v0.3.1 && go mod tidy`, then (for each step) `<library checkout>/migrations/vFROM-to-vTO/migrate-check.sh .` (for this bump `v0.2.0-to-v0.3.0`) until it exits `0`, then `go build ./... && go vet ./... && go test ./...`.
4. `quotactl capabilities` (same version) on staging; compare the capability line with the previous one, and read any `quota config:` warnings; then the shadow-day if any enforcement semantics changed.
5. Upgrade `quotactl` to the same tag (`go install …/cmd/quotactl@v0.3.0`; `quotactl --version` then prints `v0.3.0`, where a v0.1.9 build printed `dev`).

Rollback: pin the previous tag and redeploy. From v0.3.0 to v0.2.0: a config that omits `enforcement.enabled` goes back to allowing everything, so write the key before you rely on either version. From v0.2.0 to v0.1.12: v0.2.0 writes nothing v0.1.12 cannot read; keep the old env names set until you will not roll back (v0.1.12 does not read the new ones); rolling back re-opens the no-limit admit on an unresolved tier.

**A2. Upgrade `ab0t-quota` (Python).** `pip install "ab0t-quota[all] @ git+https://github.com/ab0t-com/ab0t-quota.git@v0.7.2"`. Kits: `migrations/vFROM-to-vTO/CLIENT_NOTICE.md` in the library's repository. 0.7.0 → 0.7.1 is additive (nothing to change): the price list goes to billing at startup (`/quota/capabilities` → `price_list: "published(sha256:…)"`), the opt-in member-joined gift, the gift on the person's workspace, and a startup WARNING when `enforcement.enabled` or a tier's `credit_grant.reset_on_downgrade` is omitted (Python has always used `true` for both; the warning exists because Go used `false` before v0.3.0). 0.6.10 → 0.7.0 is a minor with changed behaviour (no built-in tiers, the `BILLING_SERVICE_*` / `PAYMENT_SERVICE_*` env names first): read its notice before crossing it.

**B. Python ↔ Go.** The same `quota-config.json` drives both; Redis key shapes, grant dedup keys and the last-known-good tier record are shared, so a Python service and a Go service can run side by side on one Redis. The known differences, so you are not surprised:

| topic | Python `ab0t-quota` (0.6.7) | Go `ab0t-quota-go` (0.1.9 / 0.1.10) |
|---|---|---|
| mesh env vars | `AB0T_MESH_API_KEY`, `AB0T_CONSUMER_ORG_ID` | `AB0T_QUOTA_BILLING_URL/_TOKEN`, `AB0T_QUOTA_PAYMENT_URL/_TOKEN`, `AB0T_QUOTA_SERVICE_TOKEN` |
| `engine_mode: "bridge"` (hosted enforcement) | yes | refused: `out of scope for v0.1.0` |
| `storage.redis_url: "memory://"` | refused (`QUOTA-CFG-005`) | allowed for one dev process |
| `enforcement.shadow_mode`, `global_kill_switch` | honoured (kill switch denies, as in Go) | honoured |
| missing `tiers[]` | `QUOTA-CFG-004` | `config: tiers[] is required` |
| `redis_key_prefix` | default `quota` | must be `quota` or absent |
| CLI | `python -m ab0t_quota provision\|preflight\|doctor\|events\|replay\|backfill` | `quotactl subscribe-events\|events\|replay\|backfill\|delete-user\|capabilities\|doctor\|provision` (`events` / `delete-user` cannot reach your ledger: v0.1.10 refuses, v0.1.9 reads an empty stub) |
| default JWT tier claim | documented as `org_tier` in some templates | `tier` (`jwt_claim_key` to change) |
| `credit_grant` with no `trigger` | grants nothing | treated as `signup` (v0.1.10 warns at boot); write the trigger |
| sign-up grant idempotency key sent to billing | `user:{user}:initial_credit:{tier}` (per the `dedup` policy) | the same with the built-in granter (v0.1.10); a hand-written granter sends its own (SOP 10 step 2) |

The Go repository's `MIGRATION_FROM_PYTHON.md` tail ("Redis/ledger wire in v0.2") is stale; v0.1.9 and v0.1.10 have them.

**C. Billing and payment API changes.** The ones that already bit consumers: money-in routes require a non-blank `idempotency_key` (`422` without); `commit` and `settle` want the **inputs** (`started_at`, `stopped_at`, `hourly_rate`, `allocation_fee`), not a cost; `settle` answers `settled`/`already_accounted` and a `409` must not be interpreted. Payment: amounts are dollars; enum values are lower case; the plan-checkout response key is `url`. Ask support (`platform-team@ab0t.com`) to send you billing and payment change notes.

**D. Keyspace v1 → v2** (service-segmented counter keys; needed before two services share one Redis safely). Declare `service_name`; set `storage.keyspace_dual_write: true` and run through one full period; then `storage.keyspace_version: 2`; later drop dual-write. The boot guards refuse out-of-order steps (`KEYSPACE BOOT GUARD refused to start (K-8, spec §3.3)`; `QUOTA-CFG-011` version regression, `QUOTA-CFG-012` brownfield orphaning). Dual-write against a store without dual-op support is refused at runtime.

**E. Moving an existing metering integration onto the library.** Keep your direct billing calls (SOP 11) for reservations and settlements; let the library take the per-request check/spend path first in shadow; turn on paid mode only when the outbox gates are met. Do not run two writers of usage for the same resource at once (double billing).

## What you'll see

After an upgrade: the same capability line, or new `WhyOff` entries naming what the new version now requires (`outbox …`, `QUOTA-CFG-00x`). After keyspace dual-write: counters appear under both key shapes until you flip.

## If it goes wrong

- Service refuses to boot after a bump with a `QUOTA-CFG-00x` message: the changelog told you; the message names the config key, the env var, and the remedy.
- `quota.Setup: enable_paid but the billing chain is SEVERED — …`: a gate from v0.1.4; fix the named link, or, if the service does not meter into billing yet, pass `Options.EnablePaid=&false` (SOP 05 step 4; v0.1.10's message says so). `outbox.allow_ephemeral: true` in dev only.
- A script or CI step that used to pass now fails after the v0.1.10 bump: `quotactl` now exits non-zero when what it was asked to do did not happen. Read the error; the step was failing silently before.
- Counters appear to reset after an upgrade: a keyspace change (D) or a renamed resource (SOP 14). Billing is unaffected.
- Python and Go disagree on a decision for the same org: check both deploy the same `quota-config.json` and the versions in the table, and that both see the same tier (same tier provider and claim) before suspecting Redis.

## Coming

- **Migration kits with a checker for every release that changes behaviour**, as `auth-sdk-go` ships. *Today:* the Go library ships one per behaviour-changing release since v0.1.10 (`migrations/v0.1.9-to-v0.1.10/` … `v0.2.0-to-v0.3.0/`, step A.3) and the Python library ships a client notice per release (step A2); for older bumps, the CHANGELOG and this SOP.
- **Semver that signals breakage** (minor for breaking). *Today:* recent releases do (Go v0.2.0 and v0.3.0 are minors for their changed defaults; Python 0.7.1 is an additive patch), but still read every entry.
- **Go supporting bridge mode.** *Today:* the table above.
- **A published change feed for billing and payment.** *Today:* ask support for change notes.

## Next

SOP 17, troubleshooting.
