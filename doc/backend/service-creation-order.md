# MemeTokenHub Service Creation Order

## Purpose

This document defines the required implementation order for MemeTokenHub's backend services. It complements the [microservice integration blueprint](microservice-integration-instructions.md): that blueprint defines how services communicate, while this document defines when each service should be built and what must be complete before the next service begins.

The order is dependency-driven, not a deployment coupling requirement. Once delivered, every service remains independently deployable, owns its database, and communicates only through documented APIs and integration events. Teams may prepare later services against versioned contracts and mocks, but a stage is not integration-complete until its listed prerequisites pass.

## Foundation Before Service 1

Complete these platform foundations before implementing a domain service:

1. Create independently versioned shared packages for JWT validation, RFC 7807 errors, correlation/tracing, event envelopes, and infrastructure helpers. Shared packages must not contain domain business logic.
2. Provision local/development infrastructure: API Gateway routing, one logical MongoDB database per service, Azure Service Bus topics/subscriptions and dead-letter queues, secret storage, and observability.
3. Publish OpenAPI and event schemas with compatibility checks. Create provider stubs for Privy, blockchain data, object storage, Helio, email, push, and SMS.
4. Establish CI checks for unit, integration, component, consumer-contract, migration/index, and event-schema tests.

This foundation is **stage 0**, not a microservice. Follow `shared-library-instructions.md` for package boundaries and do not turn the shared library into a distributed monolith.

Every row below is a separate GitHub repository. The shared library is also a separate repository and is consumed only as a versioned NuGet package. Never place multiple services in one solution, add cross-repository project references, or use Git submodules to couple their builds.

| Component | GitHub repository | Solution |
| --- | --- | --- |
| Shared library | `memetokenhub-shared` | `MemeTokenHub.Shared.sln` |
| User Service | `memetokenhub-user-service` | `MemeTokenHub.UserService.sln` |
| Token Service | `memetokenhub-token-service` | `MemeTokenHub.TokenService.sln` |
| Social Service | `memetokenhub-social-service` | `MemeTokenHub.SocialService.sln` |
| Claim Service | `memetokenhub-claim-service` | `MemeTokenHub.ClaimService.sln` |
| Payment Service | `memetokenhub-payment-service` | `MemeTokenHub.PaymentService.sln` |
| Notification Service | `memetokenhub-notification-service` | `MemeTokenHub.NotificationService.sln` |

## Required Service Order

| Order | Service | Why it is created here | Exit criteria before continuing |
| --- | --- | --- | --- |
| 1 | **User Service** | All protected workflows require platform identity, Privy exchange, JWTs, public profiles, and capabilities. Later services need a stable way to validate users without reading User data. | Privy exchange, `/me`, public profiles, capability policies, service-authenticated identity validation, `UserUpdated`/`SocialChannelVerified` outbox publishing, and User-owned database tests pass. |
| 2 | **Token Service** | Social actions, claims, and token-related payments require canonical project and network identifiers. It depends only on User for owner validation and can initially expose empty social projections. | Draft/create/update/publish, discovery/detail/network routes, owner validation, signed media flow, `TokenPublished` outbox publishing, and Token-owned database tests pass. |
| 3 | **Social Service** | It requires stable User and Token contracts to validate follows, votes, KOL support, engagement, and posts. It becomes the sole writer for community relationships and engagement. | Follow, like/comment, vote, support, post/feed, reputation, idempotency, User/Token validation, projection consumption, social event publishing, and Social-owned database tests pass. |
| 4 | **Claim Service** | Claims require authoritative users and tokens. Building it after Social also allows verified identity and public activity contracts to be exercised end to end without Claim directly mutating either service. | Evidence upload/scanning, submission/history, moderator review, appeal state machine, User/Token validation, private/public DTO redaction, atomic `ClaimApproved` outbox, and Claims-owned database tests pass. |
| 5 | **Payment Service** | Creator subscriptions and premium posts require stable User, Token, and Social post contracts. Payment must be integrated only after server-owned offers and entitlement subjects can be validated. | Checkout, Helio signature verification, idempotent webhook processing, immutable ledger, subscription/entitlement APIs, reconciliation, atomic `PaymentConfirmed` outbox, and Payments-owned database tests pass. |
| 6 | **Notification Service** | Notification is intentionally last because it consumes events from every other bounded context and must never block their request paths. Earlier services are complete without synchronous notification delivery. | All required event consumers, local recipient projections, preferences/inbox, templates, provider adapters, deduplication, retry/dead-letter handling, replay, and Notifications-owned database tests pass. |

## Dependency Graph

```text
Stage 0: contracts, infrastructure, shared packages
                         |
                         v
                  1. User Service
                         |
                         v
                  2. Token Service
                         |
                         v
                  3. Social Service
                    /           \
                   v             v
           4. Claim Service  5. Payment Service
                    \           /
                     v         v
                  6. Notification Service
```

The numbered order is the default delivery sequence. Claim and Payment have no direct database dependency on each other; after Social Service is stable, separate teams may build steps 4 and 5 concurrently. If delivery is parallelized, retain their order numbers for release readiness and do not begin Notification integration until both event contracts are available.

## Integration Gates Between Stages

### After User Service

- The Gateway can exchange a Privy token and forward a platform JWT that every service validates with the same issuer, audience, signature, expiry, and capability semantics.
- Service credentials can call a narrow identity-validation contract; downstream services never forward a user JWT as service authentication.
- `UserUpdated` can be published from an outbox, deduplicated by a test consumer, and replayed.

### After Token Service

- A Developer can create and publish a project using User capability/ownership validation.
- `TokenPublished` is observable on Service Bus with the standard envelope and contains no private owner data.
- Token remains available when future Social or Notification consumers are offline.

### After Social Service

- Social validates opaque User and Token identifiers over bounded APIs and never reads their databases.
- Token consumes Social events idempotently and updates eventually consistent counts without accepting engagement writes itself.
- Duplicate and out-of-order follow, vote, support, and post events pass component tests.

### After Claim Service

- Claim approval commits the moderation state, immutable audit record, and outbox record atomically.
- User and Token consume `ClaimApproved` into local projections; evidence and reviewer notes never enter the event.
- Unavailable downstream consumers do not make a completed review fail.

### After Payment Service

- Only a signature-verified Helio webhook can confirm money or grant entitlement.
- Social can make an authenticated entitlement decision without accessing Payment storage.
- No `PaymentConfirmed` consumer changes organic rank, reputation, votes, KOL support, or verification.

### After Notification Service

- Notification can rebuild local recipient projections and inbox state by replaying integration events.
- Source-service requests succeed while Notification is unavailable, and queued messages resume after recovery.
- Opt-outs, deduplication, batching, retry, dead-letter, and provider-failure scenarios pass end-to-end tests.

## Rules for Parallel Development

1. Treat checked-in OpenAPI and event schemas as the contract. A mock must reproduce documented success, RFC 7807 error, authorization, pagination, idempotency, and timeout behavior.
2. Do not replace a missing dependency with cross-service database access or duplicated business data ownership.
3. Use provider and service stubs only in development/tests. Production readiness requires consumer-driven contract tests against the real preceding service.
4. Additive contract changes are preferred. Breaking API or event changes require a new version and a migration window in which consumers accept the prior version.
5. A later service may be coded early, but it cannot be marked complete or deployed as an enabled production dependency until every preceding integration gate passes.

## Final System Readiness

After Service 6, run the end-to-end workflows from the integration blueprint: project launch, KOL support and community sentiment, claim approval, and paid insight. Verify correlation propagation, service authentication, eventual-consistency UX, outbox lag, consumer replay, dead-letter recovery, independent service failure, and database isolation. The backend is ready only when no workflow requires a cross-service database connection or synchronous Notification call.
