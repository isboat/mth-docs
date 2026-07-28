# Payment Service Detailed Instructions

## Repository, Solution, and Project Names

Create this service in its own GitHub repository. Use these names exactly so build automation, package references, and observability resource names remain predictable:

| Item | Required name |
| --- | --- |
| GitHub repository | `memetokenhub-payment-service` |
| Solution | `MemeTokenHub.PaymentService.sln` |
| API project | `src/MemeTokenHub.PaymentService.Api/MemeTokenHub.PaymentService.Api.csproj` |
| Unit tests | `tests/MemeTokenHub.PaymentService.UnitTests/MemeTokenHub.PaymentService.UnitTests.csproj` |
| Integration tests | `tests/MemeTokenHub.PaymentService.IntegrationTests/MemeTokenHub.PaymentService.IntegrationTests.csproj` |
| Contract tests | `tests/MemeTokenHub.PaymentService.ContractTests/MemeTokenHub.PaymentService.ContractTests.csproj` |
| MongoDB database | `MemeTokenHubPayments` |

Bootstrap the repository from its root:

```bash
dotnet new sln -n MemeTokenHub.PaymentService
dotnet new webapi -n MemeTokenHub.PaymentService.Api -o src/MemeTokenHub.PaymentService.Api
dotnet new nunit -n MemeTokenHub.PaymentService.UnitTests -o tests/MemeTokenHub.PaymentService.UnitTests
dotnet new nunit -n MemeTokenHub.PaymentService.IntegrationTests -o tests/MemeTokenHub.PaymentService.IntegrationTests
dotnet new nunit -n MemeTokenHub.PaymentService.ContractTests -o tests/MemeTokenHub.PaymentService.ContractTests
dotnet sln MemeTokenHub.PaymentService.sln add src/MemeTokenHub.PaymentService.Api/MemeTokenHub.PaymentService.Api.csproj tests/MemeTokenHub.PaymentService.UnitTests/MemeTokenHub.PaymentService.UnitTests.csproj tests/MemeTokenHub.PaymentService.IntegrationTests/MemeTokenHub.PaymentService.IntegrationTests.csproj tests/MemeTokenHub.PaymentService.ContractTests/MemeTokenHub.PaymentService.ContractTests.csproj
dotnet add tests/MemeTokenHub.PaymentService.UnitTests/MemeTokenHub.PaymentService.UnitTests.csproj reference src/MemeTokenHub.PaymentService.Api/MemeTokenHub.PaymentService.Api.csproj
dotnet add tests/MemeTokenHub.PaymentService.IntegrationTests/MemeTokenHub.PaymentService.IntegrationTests.csproj reference src/MemeTokenHub.PaymentService.Api/MemeTokenHub.PaymentService.Api.csproj
dotnet add tests/MemeTokenHub.PaymentService.ContractTests/MemeTokenHub.PaymentService.ContractTests.csproj reference src/MemeTokenHub.PaymentService.Api/MemeTokenHub.PaymentService.Api.csproj
dotnet add src/MemeTokenHub.PaymentService.Api/MemeTokenHub.PaymentService.Api.csproj package MemeTokenHub.Shared --version <pinned-version>
```

Do not add another service repository as a project reference or Git submodule. Consume `MemeTokenHub.Shared` from the private NuGet feed with a centrally pinned version, and communicate with other services only through versioned HTTP/event contracts. The API project may later be split into Domain, Application, and Infrastructure projects inside this same solution without changing the repository or solution name.

## Overview

The Payment Service handles payment processing for Meme Token Hub, integrating with Helio for checkout flows. Based on the project overview and component diagram, it supports token purchases and transaction management.

## Purpose and Responsibilities

The Payment Service handles:
- Initiating checkouts via Helio integration.
- Confirming payments and generating receipts.
- Storing transaction history.
- Updating user dashboards post-purchase.

It ensures secure payment processing.

## Tech Stack

- **Framework**: ASP.NET Core API.
- **Database**: MongoDB.
- **External Integration**: Helio API for payments.
- **Communication**: REST APIs and Azure Service Bus for required transactional-outbox event publishing.
- **Deployment**: Azure App Service.

## Data Models

### Payment Document (MongoDB Collection: Payments)

```json
{
  "_id": "ObjectId",
  "paymentId": "string",
  "userId": "string",
  "tokenId": "string",
  "amount": "number",
  "currency": "string",
  "status": "enum", // "Pending", "Completed", "Failed"
  "helioTransactionId": "string",
  "receiptUrl": "string",
  "createdAt": "DateTime",
  "completedAt": "DateTime"
}
```

## API Endpoints

Base URL: `/api/payments`

1. **POST /api/payments/checkout**
   - Initiate checkout.
   - Body: { "userId": "string", "tokenId": "string", "amount": "number" }.
   - Response: Checkout URL or session.

2. **POST /api/payments/confirm**
   - Confirm payment (webhook from Helio).
   - Body: Helio payload.
   - Response: Success.

3. **GET /api/payments/{userId}/history**
   - Get user's payment history.
   - Auth: Required.

## Database Schema and Operations

- **Collection**: Payments.
- **Indexes**: userId, tokenId, status, createdAt.

## Integration with Other Services

- **User, Token, and Social Services**: Validate referenced actors/resources through service-authenticated APIs when checkout requires immediate validation.
- **Notification Service**: Consumes `PaymentConfirmed`; no service may write Payment collections directly.

## Implementation Guidance

### ASP.NET Core Setup
1. Create Web API project.
2. Add packages: `MongoDB.Driver`, `Helio SDK or HTTP client`, `Azure.Messaging.ServiceBus`.
3. Configure MongoDB in `appsettings.json`.
4. Add shared services, JWT authentication, and messaging:
   - `services.AddSharedServices(configuration);`
   - `services.AddJwtAuthentication(configuration);`
   - `services.AddMongoDb(connectionString, "MemeTokenHubPayments");`
   - `services.AddServiceBusMessaging(configuration);`
   - `app.UseAuthentication();`
   - `app.UseAuthorization();`
5. Implement controllers, services, repositories, the transactional outbox, and event publishers.

### Key Classes
- `PaymentController`
- `PaymentService`
- `PaymentRepository : BaseRepository<Payment>`

### Security
- Use shared JWT validation from the shared library for user-facing endpoints.
- Protect purchase history and checkout endpoints with `[Authorize]`.
- Secure webhooks by validating Helio signatures.

### Testing
- Mock Helio for tests.

### Deployment
- Publish to Azure App Service.

## Example Workflow

1. The frontend calls `POST /api/payments/checkout`; Payment Service creates the provider session and returns its URL.
2. The frontend redirects to Helio. Helio calls `POST /api/payments/confirm` with a signed webhook.
3. Payment Service confirms payment and entitlement atomically, records an outbox event, and returns independently of downstream consumers.

This spec enables an AI agent to build the Payment Service.
## Mission-Aligned Creator Monetization Contract

Payments may fund clearly labelled KOL subscriptions, tips, and premium insights. Monetization must remain separate from organic rankings, sentiment, verification, and KOL-support timestamps. The Payment Service owns entitlements and webhook-confirmed payment state; the browser never grants access based on a checkout callback.

Add payment `purpose` (`TokenPurchase`, `CreatorSubscription`, `Tip`, or `PremiumPost`), `creatorId`, optional `postId`, and transparent platform/creator fee fields. Store payout configuration outside public user data.

### Additional Endpoints

1. **POST /api/payments/creator-checkout**
   - Start a subscription, tip, or premium-post checkout.
   - Body: `{ "creatorId": "string", "purpose": "CreatorSubscription|Tip|PremiumPost", "postId": "string?", "amount": "number", "currency": "string" }`.
   - Auth: Required.

2. **GET /api/payments/me/entitlements**
   - Return active creator subscriptions and purchased premium-post access.
   - Query: `creatorId`, `postId`.
   - Auth: Required.

3. **DELETE /api/payments/subscriptions/{subscriptionId}**
   - Cancel renewal without revoking access already paid through its expiry.
   - Auth: Required (subscription owner).

4. **GET /api/payments/creators/me/earnings**
   - Return authenticated creator earnings and transaction summaries.
   - Query: `from`, `to`, `limit`, `offset`.
   - Auth: Required (KOL/Creator).

Amounts and access products must be resolved and validated server-side rather than trusted from the client. Verify Helio signatures, make webhook processing idempotent, disclose price/fees/renewal terms before redirect, and publish payment events for notifications only after server confirmation.

## Service Build Blueprint

Implement Payment Service as the only authority for checkout, webhook-confirmed state, subscriptions, entitlements, and earnings. Follow `microservice-integration-instructions.md` and keep money entirely separate from organic ranking.

### Components and Dependencies

- Separate checkout offers/requests, webhook payloads, payments, subscriptions, entitlements, ledger entries, and public receipt DTOs.
- Validate user/creator through User Service, token through Token Service, and premium post metadata through Social Service before checkout. Resolve price, currency, fees, and beneficiary from server-owned configuration.
- Helio webhook signature verification occurs before parsing business fields. Store provider event ID and enforce a unique index for idempotency.
- Payment/entitlement/ledger updates and `PaymentConfirmed` outbox entry commit atomically. Notification consumes the event; no organic Social/Token projection may consume it for scoring.
- Provide a service-authenticated entitlement decision API for Social in addition to the documented user-facing entitlement list.

### Implementation Order and Definition of Done

1. Define state machines and immutable ledger/fee DTOs, indexes, offer validation, and authorization policies.
2. Implement checkout, webhook confirmation, history/receipts, subscriptions, entitlements, earnings, and cancellation.
3. Add outbox, reconciliation job, provider retry handling, payout reporting, correlation, and audit logs.
4. Test forged/replayed webhooks, duplicate checkout keys, amount tampering, partial failure, currency/fee rounding, cancellation expiry, entitlement authorization, provider outage, and reconciliation.
5. The service is complete only when client callbacks cannot grant access, ledger totals reconcile, and no payment changes rank/reputation/sentiment.
