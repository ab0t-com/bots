---
name: auth-obo-token-exchange
description: >-
  Let an app or agent call another ab0t mesh service on behalf of a signed-in person (on-behalf-of,
  OAuth 2.0 Token Exchange, RFC 8693), with the call attributed to "app A acting for person U" and
  limited to what U holds and granted. Use when a client wants to "set up OBO", "act for a user",
  "token exchange", get an actor token, create a may_act / delegation grant, use auth-sdk-go TokenFor
  or ExchangeToken, run `authsetup obo-actor` / `obo-enable` / `obo-disable` (incl. `--allow-write`, a subject
  whose org requires MFA), read who is acting in the receiving service (acting_as / delegation_chain), ask about
  write delegation, a consent step, overnight / connected agents, device sign-in for a CLI, private_key_jwt client
  sign-in or agent sponsors, or debug invalid_target, invalid_scope, invalid_request / invalid_grant,
  invalid_client on the token endpoint.
---

# On-behalf-of: your app acting for a signed-in person

## What this is

Sometimes your app (or an agent) must call another mesh service *as the person using it*: read their
documents, list their projects. Token exchange gives your app a short-lived token for that one
service, carrying the person as the subject and your app as the actor, limited to what the person
holds and agreed to, so the other service can enforce and audit it without ever seeing the person's
own token.

## The picture

```
person U ──signs in──► your app A ──TokenFor(B, scope, U's session)──► auth  /auth/oauth/token
                                                                         │ checks: A is A, U's token is valid,
                                                                         │ U granted A this scope, B is a known audience
                         A ──Bearer <delegated token>──► service B ◄─────┘ (~15 min, no refresh token)
```

| piece | what it is | made by |
|---|---|---|
| A's identity | a confidential OAuth client + a service account (the **actor id**) in the org whose resource A calls | `authsetup obo-actor` (once) |
| U's grant | "A may act for me with these permissions" (read-only unless U consents to writes), created with U's own token | `authsetup obo-enable`, or `GrantDelegation` in the SDK (once per person) |
| the audience | B's registered service audience on that org, or `SELF:<org id>` | fixed when the org was created |
| the token | delegated, scoped, ~15 minutes | `TokenFor` per request (cached) |

Two calls, one API: `TokenFor(ctx, resource, scope, nil)` gets a token for **A as itself** (client
credentials); `TokenFor(…, session)` gets one **for person U** (token exchange).

## Do this (the default path, Go, `auth-sdk-go` v0.12.1+)

1. **Give A its identity**, as an admin of the org whose resource A will call (dev first):
   ```sh
   authsetup --env dev obo-actor --dry-run
   authsetup --env dev obo-actor --actor-scope <service>.read.<resource>
   ```
   It prints the service account's **user id** (the actor id), the client id and the client secret
   (shown **once**; store it in your secrets manager). `--org <org id>` targets another org; `--rotate`
   re-mints the secret (the client id changes); `--disable` revokes it.
2. **Each person grants A once**, with their own token, from a session in that same org:
   ```sh
   authsetup --env dev obo-enable --actor <actor id> --audience <B> --scope <service>.read.<resource> \
     --subject-token "$U_TOKEN" --dry-run          # then again without --dry-run
   ```
   or in your app: `c.GrantDelegation(ctx, auth.DelegationGrant{ActorID: actorID, Scope: []string{"…"}}, personToken)`.
   `obo-enable` is read-only by default. The action word may sit in either position,
   `<service>.<action>.<resource>` (`workspace.read.drive`) or `<service>.<resource>.<action>`
   (`audit.events.read`), and must be `read`, `list`, `get`, `view`, `describe`, `show` or `search`; a permission is
   refused when any word after the service is `write`, `create`, `update`, `delete`, `admin`, `execute`, `manage`,
   `cross_tenant` or `impersonate`, or when it has a wildcard. When the service declares its read-only permissions
   in the registry (`read_only_permissions`), a read-only grant may carry only those: the declaration narrows the
   name rule, never widens it, and a service that declares nothing keeps the name rule. If the registry cannot be
   read, `obo-enable` stops and asks you to retry; it never grants blind. To delegate writes too, the person adds
   `--allow-write` (their explicit consent, e.g. `--scope workspace.write.decks --allow-write`); wildcards and
   `admin`, `cross_tenant` or `impersonate` permissions are never delegated, even then, and the auth service still
   refuses anything the person does not hold. It refuses if B is not that org's audience. Revoke with
   `authsetup --env dev obo-disable --actor <actor id> --subject-token "$U_TOKEN"`.
   **The person's org requires a second sign-in step (MFA)?** `--subject-email` / `--subject-password` cannot
   finish that sign-in; authsetup (0.5.30) says `this person's org requires MFA — sign in in a browser (the org's
   hosted sign-in page, which asks for the second step) and pass the access token with --subject-token instead`
   (or, when they have nothing set up yet, that they set up an authenticator app there first). The short-lived
   challenge token is never printed and is redacted from the run journal. Use `--subject-token`.
3. **Per request**, get a token and call B:
   ```go
   c := auth.New(authURL,
       auth.WithClientCredentials(clientID, clientSecret),   // A's client, sent as HTTP Basic
       auth.WithLegacyActorExchange("<B's audience>"),        // today's exchange shape; delete when the service accepts the target shape
   )
   tok, err := c.TokenFor(ctx, "<B's audience>", "<service>.read.<resource>", auth.StaticSession(personToken))
   if err != nil { /* see the table below; never treat an error as allowed */ }
   req.Header.Set("Authorization", "Bearer "+tok.AccessToken)
   ```
   Tokens are cached until 30 s before expiry, so call `TokenFor` per request. Never forward a token
   you received to another service; get your own. The raw form is `ExchangeToken` (with an actor token
   from `OAuthToken` client credentials); prefer `TokenFor`.

The full wire contract and a runnable program: the SDK repository's `docs/OBO_TOKEN_EXCHANGE.md` and
`examples/obo` (`https://github.com/ab0t-com/auth-sdk-go`).

## What your customers notice

- They approve once (the grant), can revoke any time, and B's audit trail shows "A acting for U".
- A can only ever do what U holds **and** granted **and** A asked for; anything wider is refused, not
  silently granted. A token lives about 15 minutes; asking again re-checks everything, so a revoked
  grant stops working on the next request.
- A grant is per org: a person who works in several orgs grants in each one separately.

## In service B: who is acting

The user your library hands B is the **person** (`user_id`); the acting app or agent rides along, so B can
record "the assistant changed this for Dana":
- **Python `ab0t-auth` 0.1.7:** `AuthenticatedUser.acting_as` (the party acting for `user_id`, the outermost
  actor), `delegation_scope` (what was delegated), `delegation_chain` (`(person, newest actor, …, oldest actor)`)
  and the property `is_delegation`. Filled from a delegation token and from the auth service's answer for an
  act-as key; `None` / `()` for an ordinary sign-in. `permissions` is unchanged.
- **Go `auth-sdk-go`:** the validated `Actor` carries `IsDelegation`, `ActingAs`, `DelegationScope`,
  `DelegationChain`; a locally verified token has `AccessTokenClaims.IsDelegation()`.
- **A reply that does not say yes or no is "try again", never "no".** From `ab0t-auth` 0.1.7 and `auth-sdk-go`
  0.12.5, a successful auth-service reply with no boolean decision (empty, `{}`, `null`, a string) is answered
  **503** and never cached (Go: `ErrMalformedDecision`, which wraps `ErrUnavailable`). A real
  `{"allowed": false}` is still 403. Do not turn the 503 into a deny or an allow.

## Newer delegation features (check where they run before you rely on one)

The auth service runs on more than one server behind the same address. The features marked **partial** below
are answered by only some of them today, so a request can reach a server without the feature and get `404`.
Treat them as **Coming** for production flows; build on the "everywhere" rows.

| feature | how | today |
|---|---|---|
| Write delegation with explicit consent | `obo-enable --allow-write` (above); or `POST /delegation/grant` / `GrantDelegation` with the person's token and the write permission they hold | everywhere |
| A service declares its read-only and high-risk permissions | `read_only_permissions` / `high_risk_permissions` in the service's registry entry (checked at registration: only ids the service publishes; a read-only id may carry no write word) | everywhere |
| Overnight agent, today's way | the agent signs in as its own service account and calls `POST /auth/delegate {"target_user_id": "<person>"}` (Go `Delegate`) about every 15 minutes, against a standing grant the person approved; each token re-checks the grant, membership and permissions | everywhere |
| CLI sign-in without a secret, today's way | browser sign-in with PKCE | everywhere |
| Consent step: the person sees the permissions in plain words (see / change / high risk) before anything is granted | `POST /delegation/consent` (same body as `/delegation/grant`) → a preview, nothing granted; then `POST /delegation/consent/{id}/approve` (every check re-run) or `/deny`; the preview expires after 10 minutes | **partial** |
| Connected (offline) agents: the person approves once, the agent's own client redeems short-lived tokens | an `offline: true` connection with `consent: "user"`; the person signs in with `scope=… offline_access`; the agent gets a refresh token bound to its own client (rotating; 90 days at most, 30 days idle); the person lists, revokes and renews under `GET/DELETE /users/me/connected-agents[/{connection_id}]`, `POST …/{connection_id}/renew` | **partial** |
| Device sign-in for a CLI on another screen (RFC 8628) | `POST /auth/oauth/device_authorization` → a `user_code` the person types at `/device`; the CLI polls the token endpoint with the device-code grant (`authorization_pending`, `slow_down`) | **partial** |
| Client sign-in with a key instead of a shared secret (`private_key_jwt`, RFC 7523) | register the client's public keys (`jwks`) at client registration; send `client_assertion_type` + `client_assertion` (RS256 or ES256, single use, at most 10 minutes ahead) to the token endpoint | **partial** |
| Agent service accounts with a human sponsor | create the service account with `agent: true` (+ `sponsor_user_id`, default you); the sponsor must be an active member; when the sponsor leaves the org the agent is suspended and its keys and sign-ins stop; org admins list agents and move the sponsor under `/organizations/{org_id}/agents`; a delegated token from such an agent names it (`act.agent`, `act.sponsor`) | **partial** |

Whatever path you use: never give an agent the person's own full token. A delegated token is narrower,
short-lived, revocable on its own, and records the agent.

## Common mistakes (and what you will see)

| wire answer | `TokenFor` returns | meaning | fix |
|---|---|---|---|
| `400 invalid_request` or `invalid_grant` | `ErrReauthenticate` | U's token was not accepted (expired, revoked, not for your app, left the org), or on today's exchange shape: no grant from this person | sign them in again, retry once; check step 2 |
| `400 invalid_target` | `ErrNoConnection` | B is not an audience this org recognises (its registered service audience, or `SELF:<org id>`) | use the right audience; it is fixed at org creation |
| `400 invalid_target` + `"suberror":"consent_required"` | `*ConsentRequired` | U can approve | send them to `consent.AuthorizationURL(…)`, then retry |
| `400 invalid_scope` | `ErrScopeNotAllowed` | asked for more than the grant or client allows | ask for less |
| `401 invalid_client` | `ErrClientAuth` | wrong client id / secret | fix, or `obo-actor --rotate` |
| `400 unauthorized_client` | `ErrClientNotEnabled` | client not registered for that grant | re-run `obo-actor` |
| 5xx, 429, network | `ErrUnavailable` | could not decide | back off; never allow |

`obo-enable` messages: `"invalid_target: the subject org mints aud=X"` (B is not that org's audience;
it cannot be changed), `"scope ... is not read-only"` / `"not declared read-only by the <service> service"` (pass
`--allow-write` only if the person means to delegate it), `"scope ... cannot be delegated"` (never
delegated), `"provide the subject's authentication"`, `"reading the permission registry (to honour each
service's read-only declaration): … — retry"` (nothing was granted; run it again), `"this person's org requires
MFA …"` (step 2: use `--subject-token`). A grant
created from a session in a child or workspace org is accepted but never used: switch to the right org
first (`SwitchOrganization`). A granted scope of `*` means a privileged actor; do not build on it.

## Check it worked

`authsetup --env dev obo-enable … --dry-run` should say the covering grant already exists (re-runs are
no-ops). Then one `TokenFor` call returns a token whose `Scope` is what you asked for, and B answers
`200`. Test your error handling with `authclienttest.NewTokenEndpoint()` from the SDK. Still stuck:
the wire `error` / `suberror`, the audience and org id you used (never a token or secret) to
`platform-team@ab0t.com`.
