---
name: objectsgrid-app-integration
description: Call the ObjectsGrid API from app code, covering access points, sign-in and tokens for servers, users and anonymous visitors, public API keys with allowedOrigins, GraphQL and REST, optimistic concurrency, webhook signature checks, errors and trace ids, and staying under the spending cap. Use when writing backend, web or mobile code that talks to ObjectsGrid, or when debugging its requests.
---

# Calling ObjectsGrid from an app

ObjectsGrid has no SDK to install: any HTTP client and any OAuth 2.0 client library work. Two things every request
carries:

```http
Authorization: Bearer <access token or API key>
X-ObjectsGrid-AccessPoint: EU
```

The access point, `EU` or `US`, is the Organization Account's region. Send it on every request, token requests
included; a wrong one answers `404` or `invalid_request`. The API is `https://apis.objectsgrid.com`.

## Credentials: one per kind of caller

| Caller | Credential | How |
|---|---|---|
| The app's servers, scripts, jobs | A `secret` service account | `POST /oauth2/token` with `grant_type=client_credentials`, HTTP Basic `<id>:<secret>`. Tokens last an hour: reuse them, renew a few minutes early |
| A person signed in to the app | Their User Account | Exchange the Google, Apple or Okta ID token: `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`, `subject_token=<ID token>`, `subject_token_type=urn:ietf:params:oauth:token-type:id_token`, `client_id=<organization account id>`, `nonce`. Keep the refresh token; each works once |
| Anonymous visitors, from the browser or a mobile app | A `public` service account's public API key | Sent as the bearer token, no token request |

Never put a secret or an admin key in a browser or mobile app: the public API key is the only credential meant for
them. On its service account, set `allowedOrigins` (the page's origins, such as `["https://shop.example.com"]`) and a
`monthlyRequestLimit`, and give it only what every visitor may see through the ABAC policy. A copied key is replaced
by a new public service account with the same tags, then the old one is disabled.

An account created without signing in comes with admin, user and anonymous API keys: use the user key or a service
account in code, and the admin key only for administration.

## GraphQL for business objects

`POST /graphql` reads exactly the fields needed, and the objects references point to, in one request:

```graphql
{ offers(where: {availability: {has: "https://schema.org/InStock"}}, first: 20) {
    items { id price priceCurrency itemOffered { ... on Product { sku name { at_language at_value } } } }
    pageInfo { endCursor hasNextPage } } }
```

Errors come in `errors`, with the error's code in `extensions.errorCode` (the same codes as REST), and the trace
id in `extensions.traceId`. The schema is at
`https://objectsgrid.com/.well-known/graphql/schema.graphql`.

## REST for the rest

Each type has `https://apis.objectsgrid.com/<path>`: `POST` creates, `GET /{id}` reads, `PUT` replaces, `PATCH`
merges (RFC 7396: `null` removes a field), `DELETE` deletes, and `POST /<path>/batch` creates up to 100, all or none.
Accounts, policies, webhooks, usage and access logs are REST only. Lists take `where`, `orderBy`, `first` (up to
100) and `after`: `GET /products?where={"sku":"TRS-42"}`.

**Never overwrite someone else's change.** Every object has `meta.objectVersion`, sent as the `ETag`. Send it back:

```bash
curl -X PATCH https://apis.objectsgrid.com/products/<id> \
  -H 'X-ObjectsGrid-AccessPoint: EU' -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -H 'If-Match: "1763025002419837"' \
  -d '{"color": "Green"}'
```

`412` means it changed since the read: read it again, reapply the change, retry. GraphQL mutations take
`expectedVersion`. `GET` with `If-None-Match` answers `304` when nothing changed, and isn't billed.

## Webhooks

Configure endpoints once with `POST /webhooks`, then `/webhooks/webhooks-config`. Each delivery is a CloudEvent
(`type` such as `OrderCreated`, `data` the object after the change) with a JWT in `Authorization: Bearer`. Verify it
before trusting the event:

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";
const JWKS = createRemoteJWKSet(new URL("https://objectsgrid.com/.well-known/objects-catalog/Webhook/jwks.json"));
await jwtVerify(token, JWKS, { issuer: "https://objectsgrid.com", audience: "<organization account id>", algorithms: ["RS256"] });
```

The issuer is `https://objectsgrid.com`, not the API's `https://apis.objectsgrid.com`. Answer `2xx` at once and work
afterwards; deliveries are at least once and may come out of order, so deduplicate by the event `id` and drop events
whose `objectversion`, as a number, is older than the last one handled. An endpoint receives only what the account
that last changed the webhook configuration may read.

## Errors

A REST error is an RFC 9457 body. Act on `code`, never on the message:

```json
{"code": "VALIDATION_FAILED", "status": 400, "detail": "The object is not valid",
 "reasons": ["/sku: required"], "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
 "instance": "https://apis.objectsgrid.com/errordetails/01JF8Q2M7XK4T9B3W6Y5N0R1ZC"}
```

- `reasons` names each field in error; `type` links the code's page; `instance` (administrators) says what went
  wrong inside, such as the policy rule that refused it. Every code is listed at
  `https://objectsgrid.com/.well-known/error-details/index.json`.
- `401` is a missing or expired token, or the ABAC policy refusing the request. `429` is the rate limit or the
  monthly spending cap: back off with growing delays. `402` `ACCOUNT_DISABLED_PAYMENT_OVERDUE` means an invoice is
  more than 30 days overdue; its `paymentURL` pays it.
- Log `X-ObjectsGrid-Trace-Id` with every failure: support and `get_error_detail` find the request by it. Send
  `X-ObjectsGrid-Trace: force` to have one request recorded in detail.
- The token endpoint answers OAuth 2.0 errors instead: `{"error": "invalid_grant"}`.

## Usage and the spending cap

Each request counts toward the month: the first 50,000 are free, then $0.0001 each, never more than the account's
`monthlyQuota`. Responses carry `X-ObjectsGrid-Quota-Used` and `X-ObjectsGrid-Quota-Limit`; alert at 80%. To use
less: batch writes, cache what rarely changes and refresh it on a webhook instead of polling, reuse access tokens for
their hour, and ask GraphQL for only the fields shown.

## Worked example: a Node.js backend lists products

```javascript
const AP = "EU", API = "https://apis.objectsgrid.com";
let token, expires = 0;
async function accessToken() {                       // reuse for the hour, renew 5 minutes early
  if (Date.now() < expires - 300_000) return token;
  const r = await fetch(`${API}/oauth2/token`, {
    method: "POST",
    headers: { "X-ObjectsGrid-AccessPoint": AP,
               Authorization: "Basic " + btoa(`${process.env.OG_CLIENT_ID}:${process.env.OG_CLIENT_SECRET}`) },
    body: new URLSearchParams({ grant_type: "client_credentials" }) });
  const t = await r.json(); token = t.access_token; expires = Date.now() + t.expires_in * 1000;
  return token;
}
const r = await fetch(`${API}/graphql`, {
  method: "POST",
  headers: { "X-ObjectsGrid-AccessPoint": AP, Authorization: `Bearer ${await accessToken()}`,
             "Content-Type": "application/json" },
  body: JSON.stringify({ query: "{ products(first: 20) { items { id sku } pageInfo { endCursor hasNextPage } } }" }) });
const { data, errors } = await r.json();
if (errors) console.error(errors[0].extensions?.errorCode, r.headers.get("X-ObjectsGrid-Trace-Id"));
```
