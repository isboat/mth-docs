# MemeTokenHub Microservice Integration Blueprint

## Purpose

This document is the implementation contract that makes the User, Token, Social, Claim, Notification, and Payment services operate as one microservice system. Each service owns its data and business rules, communicates through explicit REST or versioned events, and can be deployed, scaled, and recovered independently. Service-specific instructions remain authoritative for domain models and endpoints; this file is authoritative for integration behavior.

Use `service-creation-order.md` for the dependency-driven build sequence and the integration gate that must pass before beginning each subsequent service.

Each bounded context and the shared library lives in its own GitHub repository and .NET solution. Services consume the shared library as a pinned NuGet package and never reference another repository's project; repository, solution, project, and package names are authoritative in the corresponding service instruction file.

## Runtime Topology

```text
React SPA
   |
   | HTTPS /api/* + backend JWT
   v
API Gateway
   |-- /api/users/*         -> User Service --------> Users MongoDB
   |-- /api/tokens/*        -> Token Service -------> Tokens MongoDB
   |-- /api/social/*        -> Social Service ------> Social MongoDB
   |-- /api/claims/*        -> Claim Service -------> Claims MongoDB
   |-- /api/notifications/* -> Notification Service > Notifications MongoDB
   `-- /api/payments/*      -> Payment Service -----> Payments MongoDB
                                   |                       |
                              Helio webhooks          Azure Service Bus
                                                           |
                           versioned integration events and independent consumers
```

The API Gateway terminates public TLS, applies request-size limits and coarse rate limits, forwards correlation headers, and routes requests. Each service still validates JWTs, authorization policies, payloads, and resource ownership. Internal service endpoints and webhooks must not be exposed as ordinary browser routes.

## Non-Negotiable Service Boundaries

| Service | Owns | Must not own or directly mutate |
| --- | --- | --- |
| User | Account, private/public profile, roles/capabilities, wallet and social verification | Followers, token records, claims, payments, notification delivery |
| Token | Project/token metadata, drafts/publication, discovery indexes, denormalized social aggregates | Follow relationships, votes, KOL support, payment entitlement |
| Social | Follows, likes, comments, votes, KOL support, posts, reputation source data | User credentials, canonical token metadata, checkout/payment state |
| Claim | Claim evidence, review, appeal, audit history | Canonical profile/token data; it requests validation and emits outcomes |
| Notification | Notification inbox, delivery attempts, channel/event preferences | Source business actions; it reacts to events |
| Payment | Checkout sessions, webhook-confirmed payments, subscriptions, entitlements, earnings | Organic rank, votes, support, reputation, content bodies |

A service must never connect to another service's MongoDB database or collection. A resource identifier from another domain is stored as an opaque reference and validated through a bounded REST call when immediate correctness is required. Cross-domain views use events and local projections when eventual consistency is acceptable.

## Synchronous and Asynchronous Rules

Use synchronous REST only when the caller cannot safely complete without an immediate answer:

- Claim Service verifies the claimant and token exist before accepting a claim.
- Payment Service validates the creator, token, post, and server-side offer before creating checkout.
- Social Service validates a target exists before creating a follow, support record, vote, or token-linked post.
- API composition for frontend pages is performed by the frontend/BFF through public APIs, never by cross-database joins.

Use Azure Service Bus events for side effects and projections:

- notifications;
- token/user social aggregate projections;
- feed activity;
- reputation recalculation;
- payment entitlement notifications;
- verified claim projections.

A synchronous request must not wait for Notification Service. Return after the authoritative transaction and outbox write commit; asynchronous consumers converge afterward.

## Event Envelope and Routing

Every event uses the shared envelope:

```json
{
  "eventId": "uuid",
  "eventType": "TokenPublished",
  "schemaVersion": 1,
  "occurredAt": "2026-01-01T00:00:00Z",
  "correlationId": "uuid-or-request-id",
  "causationId": "request-or-prior-event-id",
  "producer": "token-service",
  "subjectId": "token-id",
  "payload": {}
}
```

The envelope `eventType` values in the routing table are the stable wire names. Language-specific contract classes may use an `Event` suffix (for example, `ClaimApprovedEvent`), but serialization must still emit `eventType: "ClaimApproved"`; consumers route on the wire name and `schemaVersion`, not a CLR type name.

| Producer | Event | Required consumers and outcome |
| --- | --- | --- |
| User | `UserUpdated`, `SocialChannelVerified` | Social refreshes public identity projection; Notification updates delivery identity/preferences as applicable |
| Token | `TokenPublished` | Social creates publish activity; Notification alerts followers of project/creator/network |
| Social | `FollowChanged` | User/Token projection updates counts; Notification creates follower notification |
| Social | `KolSupportChanged` | Token updates supporter aggregate; Notification alerts eligible project followers |
| Social | `TokenVoteChanged` | Token updates sentiment/trending projection; Notification may emit rate-limited milestones |
| Social | `PostPublished` | Notification alerts eligible followers; feeds index the post |
| Claim | `ClaimApproved` | User/Token applies verified projection; Notification informs claimant |
| Payment | `PaymentConfirmed` | Payment creates/updates entitlement in the same domain; Notification sends receipt/access notification |

Use a topic per bounded context or a shared integration topic with event-type subscriptions. Configure dead-letter queues, exponential retry, and alerts. Consumers must record processed `eventId` values and be idempotent. Producers use an outbox committed with the domain write; an outbox worker publishes and marks delivery. Events contain identifiers and minimal public projection fields, never secrets or evidence.

## Consistency and Failure Policy

- Authoritative writes return their current resource plus a version/ETag where concurrent edits matter.
- Cross-service counters and feeds are explicitly eventually consistent. UIs may show “updating” but must not manufacture confirmed state.
- All outbound REST calls use short timeouts, cancellation, bounded exponential retry for safe idempotent reads, and circuit breakers. Do not automatically retry non-idempotent writes without an idempotency key.
- Checkout, upload creation, publishing, claim submission/review, follows, votes, support, and event consumption require idempotency protection.
- If dependency validation is unavailable, fail with `503 Service Unavailable` and a correlation ID rather than accepting unverifiable data. Webhook endpoints may persist valid raw delivery metadata for controlled retry.
- Use UTC ISO-8601 timestamps generated by the authoritative service. Never trust browser timestamps for publication, support, verification, votes, reviews, or payment.

## API and Error Contract

All JSON APIs use camelCase and UTF-8. New list endpoints return:

```json
{
  "items": [],
  "limit": 20,
  "offset": 0,
  "total": 0
}
```

During migration, clients may adapt legacy array responses at the API-client boundary. Errors use RFC 7807 `application/problem+json` with `type`, `title`, `status`, `detail`, `instance`, `traceId`, and field-level `errors` when validation fails. Never expose stack traces, provider payloads, payment secrets, moderation-only notes, or proof evidence.

Use status codes consistently: `400` invalid syntax, `401` missing/invalid authentication, `403` insufficient capability/ownership, `404` unknown or intentionally hidden resource, `409` duplicate/version conflict, `422` valid syntax failing domain rules, `429` rate limit, `503` unavailable dependency.

## Identity, Authorization, and Service Authentication

1. The SPA exchanges a Privy token through User Service and receives the platform JWT.
2. Every public-facing service validates issuer, audience, signature, expiry, subject, and capability claims using the shared library.
3. Policies are capability-based (`projects:write`, `support:write`, `moderation:claims`, `content:monetize`) while role names supply default capability sets.
4. Path `userId` must match JWT subject unless an explicit moderation/admin policy applies. Prefer `/me` routes.
5. Service-to-service REST uses managed identity or OAuth2 client credentials with a service audience, never a forwarded end-user JWT as proof that the calling service is trusted. Forward user context separately only when needed for audit.
6. Rotate signing keys and provider secrets through managed secret storage. Never log tokens, authorization codes, wallet signatures, webhook bodies containing sensitive fields, or signed upload URLs.

## Observability

Propagate W3C `traceparent` and `X-Correlation-ID` through the Gateway, REST calls, outbox records, and event envelopes. Each service exposes authenticated/internal `/health/live` and `/health/ready` endpoints; readiness checks its own required datastore and messaging dependencies without querying every service. Emit structured logs and metrics for latency, error rate, dependency failures, outbox lag, queue depth, dead letters, webhook failures, and consumer lag. Do not include PII or content bodies in metrics labels.

## End-to-End Workflows

### Project launch

1. Developer exchanges Privy auth and User Service returns `projects:write`.
2. Token Service creates signed media uploads, accepts a draft, validates official links/contract/network, then publishes it.
3. Token Service commits token plus `TokenPublished` outbox entry and returns the server timestamp.
4. Social creates activity; Notification alerts followers; discovery exposes the published project.

### KOL support and community sentiment

1. User Service verifies the KOL's social channel and emits `SocialChannelVerified`.
2. Social validates KOL capability and token existence, then records server-timestamped support and emits `KolSupportChanged`.
3. Fan votes or follows through Social; Social emits idempotent change events.
4. Token consumes events to update aggregates and transparent trending; Notification applies preferences and batching.

### Claim approval

1. Claim validates User and Token references and stores private evidence.
2. Moderator reviews using a capability-protected route; Claim records audit data and emits `ClaimApproved` through its outbox.
3. User/Token update verification projections idempotently; Notification informs the claimant.

### Paid insight

1. Social owns post metadata/access policy; Payment validates its server-side product and creates Helio checkout.
2. Helio calls the signature-protected webhook. Payment idempotently confirms the payment and entitlement, then emits `PaymentConfirmed`.
3. Social checks Payment entitlement synchronously when serving protected content or uses a short-lived entitlement decision cache.
4. Notification sends confirmation. No payment event is consumed by organic rank or reputation logic.

## Delivery Checklist for Every Service

- Controller DTOs do not expose persistence documents directly.
- OpenAPI describes auth, request/response DTOs, errors, pagination, and idempotency headers.
- Domain write and outbox entry commit atomically.
- Consumers are idempotent and have retry/dead-letter tests.
- REST clients have timeout, circuit-breaker, correlation, and service-auth handlers.
- Unit tests cover domain rules; integration tests cover MongoDB, auth policies, and contracts; component tests cover events.
- Consumer-driven contract tests run between producers/consumers before deployment.
- Database indexes and retention policies match documented access patterns.
- Health, logs, traces, metrics, dashboards, and alerts are defined.
- Deployment supports rolling upgrades and at least one prior event schema version.
