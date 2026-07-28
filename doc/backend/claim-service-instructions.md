# Claim Service Detailed Instructions

## Repository, Solution, and Project Names

Create this service in its own GitHub repository. Use these names exactly so build automation, package references, and observability resource names remain predictable:

| Item | Required name |
| --- | --- |
| GitHub repository | `memetokenhub-claim-service` |
| Solution | `MemeTokenHub.ClaimService.sln` |
| API project | `src/MemeTokenHub.ClaimService.Api/MemeTokenHub.ClaimService.Api.csproj` |
| Unit tests | `tests/MemeTokenHub.ClaimService.UnitTests/MemeTokenHub.ClaimService.UnitTests.csproj` |
| Integration tests | `tests/MemeTokenHub.ClaimService.IntegrationTests/MemeTokenHub.ClaimService.IntegrationTests.csproj` |
| Contract tests | `tests/MemeTokenHub.ClaimService.ContractTests/MemeTokenHub.ClaimService.ContractTests.csproj` |
| MongoDB database | `MemeTokenHubClaims` |

Bootstrap the repository from its root:

```bash
dotnet new sln -n MemeTokenHub.ClaimService
dotnet new webapi -n MemeTokenHub.ClaimService.Api -o src/MemeTokenHub.ClaimService.Api
dotnet new nunit -n MemeTokenHub.ClaimService.UnitTests -o tests/MemeTokenHub.ClaimService.UnitTests
dotnet new nunit -n MemeTokenHub.ClaimService.IntegrationTests -o tests/MemeTokenHub.ClaimService.IntegrationTests
dotnet new nunit -n MemeTokenHub.ClaimService.ContractTests -o tests/MemeTokenHub.ClaimService.ContractTests
dotnet sln MemeTokenHub.ClaimService.sln add src/MemeTokenHub.ClaimService.Api/MemeTokenHub.ClaimService.Api.csproj tests/MemeTokenHub.ClaimService.UnitTests/MemeTokenHub.ClaimService.UnitTests.csproj tests/MemeTokenHub.ClaimService.IntegrationTests/MemeTokenHub.ClaimService.IntegrationTests.csproj tests/MemeTokenHub.ClaimService.ContractTests/MemeTokenHub.ClaimService.ContractTests.csproj
dotnet add tests/MemeTokenHub.ClaimService.UnitTests/MemeTokenHub.ClaimService.UnitTests.csproj reference src/MemeTokenHub.ClaimService.Api/MemeTokenHub.ClaimService.Api.csproj
dotnet add tests/MemeTokenHub.ClaimService.IntegrationTests/MemeTokenHub.ClaimService.IntegrationTests.csproj reference src/MemeTokenHub.ClaimService.Api/MemeTokenHub.ClaimService.Api.csproj
dotnet add tests/MemeTokenHub.ClaimService.ContractTests/MemeTokenHub.ClaimService.ContractTests.csproj reference src/MemeTokenHub.ClaimService.Api/MemeTokenHub.ClaimService.Api.csproj
dotnet add src/MemeTokenHub.ClaimService.Api/MemeTokenHub.ClaimService.Api.csproj package MemeTokenHub.Shared --version <pinned-version>
```

Do not add another service repository as a project reference or Git submodule. Consume `MemeTokenHub.Shared` from the private NuGet feed with a centrally pinned version, and communicate with other services only through versioned HTTP/event contracts. The API project may later be split into Domain, Application, and Infrastructure projects inside this same solution without changing the repository or solution name.

## Overview

The Claim Service manages claim submissions, reviews, and approvals in the Meme Token Hub. Based on the project overview and component diagram, it supports social validation workflows, enabling users to prove activity and participate in token campaigns.

## Purpose and Responsibilities

The Claim Service handles:
- Claim submission with attachments and proof fields.
- Review and approval workflows for moderators.
- Status tracking and history.
- Social validation integration.
- Guided forms for users and dashboards for reviewers.

It ensures secure, role-based claim processing.

## Tech Stack

- **Framework**: ASP.NET Core API.
- **Database**: MongoDB.
- **Communication**: REST APIs; Azure Service Bus for events.
- **Deployment**: Azure App Service.

## Data Models

### Claim Document (MongoDB Collection: Claims)

```json
{
  "_id": "ObjectId",
  "claimId": "string",
  "userId": "string", // From User Service
  "tokenId": "string", // From Token Service
  "type": "string", // e.g., "Ownership", "Activity"
  "description": "string",
  "attachments": ["string"], // URLs or file refs
  "proofFields": {
    "socialLinks": ["string"],
    "walletTx": "string"
  },
  "status": "enum", // "Pending", "Approved", "Rejected"
  "reviewerId": "string", // Moderator
  "reviewNotes": "string",
  "submittedAt": "DateTime",
  "reviewedAt": "DateTime"
}
```

## API Endpoints

Base URL: `/api/claims`

1. **POST /api/claims**
   - Submit claim.
   - Body: Claim data.
   - Auth: Required.

2. **GET /api/claims/{userId}**
   - Get user's claims.
   - Auth: Required.

3. **GET /api/claims/pending**
   - Get pending claims for review.
   - Auth: Moderator.

4. **PUT /api/claims/{claimId}/review**
   - Approve/reject claim.
   - Body: { "status": "Approved", "notes": "string" }.
   - Auth: Moderator.

## Database Schema and Operations

- **Collection**: Claims.
- **Indexes**: userId, tokenId, status, submittedAt.

## Integration with Other Services

- **User Service**: Validate claimant identity and moderation capabilities through a service-authenticated API.
- **Token Service**: Validate the project synchronously; consume approval events to update its own claim-status projection.
- **User, Token, and Notification Services**: Consume the `ClaimApproved` integration event. Claim Service never writes their data or invokes notification delivery directly.

## Implementation Guidance

### ASP.NET Core Setup
1. Create Web API project.
2. Add packages: `MongoDB.Driver`, `Azure.Messaging.ServiceBus`.
3. Configure MongoDB in `appsettings.json`.
4. Add shared services, JWT authentication, and messaging:
   - `services.AddSharedServices(configuration);`
   - `services.AddJwtAuthentication(configuration);`
   - `services.AddMongoDb(connectionString, "MemeTokenHubClaims");`
   - `services.AddServiceBusMessaging(configuration);`
   - `app.UseAuthentication();`
   - `app.UseAuthorization();`
5. Implement controllers, services, repositories, and event publishers.

### Key Classes
- `ClaimController`
- `ClaimService`
- `ClaimEventPublisher`: Publishes `ClaimApprovedEvent` to Azure Service Bus when claims are approved
- `ClaimRepository : BaseRepository<Claim>`

### Security
- Use shared JWT validation from the shared library via `services.AddJwtAuthentication(configuration);`.
- Protect endpoints with `[Authorize]` and moderator-only review routes with `[Authorize(Roles = "Moderator")]`.

### Testing
- Unit and integration tests.

### Deployment
- Publish to Azure App Service.

## Example Workflow

1. User submits claim: POST /api/claims.
2. Moderator rev
   - Update claim status in MongoDB
   - Publish `ClaimApprovedEvent` (from `MemeTokenHub.Shared.Messaging`) to Azure Service Bus
   - Notification Service listens and sends notifications

## Event Publishing

The Claim Service publishes events from the shared library:

```csharp
// In ClaimService after approving a claim
var claimApprovedEvent = new ClaimApprovedEvent
{
  ClaimId = claim.ClaimId,
  UserId = claim.UserId,
  TokenId = claim.TokenId,
  Status = "Approved"
};

await _claimEventPublisher.PublishClaimApprovedEventAsync(claimApprovedEvent);
```

The review route is `PUT /api/claims/{claimId}/review`. On approval, commit the claim transition and its `ClaimApproved` outbox record atomically; the outbox publisher then delivers the event for all interested consumers.

This spec enables an AI agent to build the Claim Service.
## Mission-Aligned Verification and Project Claims

Claims establish transparent project ownership and social identity; they are not paid promotion. Add claim types `ProjectOwnership`, `SocialIdentity`, and `OfficialRepresentative`. Proof can reference a contract-wallet signature, DNS/site proof, or a connected social channel. The service must record the proof method, immutable submission snapshot, moderation reason code, and audit timestamps while keeping sensitive raw proofs private.

### Additional Endpoints

1. **GET /api/claims/{claimId}/public-status**
   - Return only claim type, token/user identifiers, status, and verification timestamps for public badges.
   - Auth: Optional.

2. **GET /api/claims/reviewed**
   - Paginated moderator audit history.
   - Query: `status`, `reviewerId`, `limit`, `offset`.
   - Auth: Moderator.

3. **POST /api/claims/{claimId}/appeal**
   - Submit one reasoned appeal for a rejected claim.
   - Body: `{ "reason": "string", "proofFields": {}, "attachments": [] }`.
   - Auth: Required (claim owner).

4. **POST /api/claims/attachments/upload-url**
   - Return a short-lived signed upload for approved proof file types.
   - Body: `{ "fileName": "string", "contentType": "string" }`.
   - Auth: Required.

Validate token existence and claimant identity server-side. Publishing an approval updates the token/user verification projection and notifies the claimant. Never reveal reviewer-only notes or private evidence on public token/profile pages.

## Service Build Blueprint

Implement Claim Service as the private evidence and moderation bounded context, using the cross-service contract in `microservice-integration-instructions.md`.

### Components and Dependencies

- Use separate submission, review, appeal, moderator-detail, and public-status DTOs. Evidence and reviewer notes must never appear in public DTOs/events.
- Validate claimant through User Service and project through Token Service using service-authenticated REST clients before accepting a claim.
- `AttachmentService` issues restricted signed uploads and records only approved object references. Malware/type/size scanning must complete before review.
- Review and appeal transitions are an explicit state machine with optimistic concurrency. Approval and `ClaimApproved` outbox write commit together.
- User, Token, and Notification consume approval events. Claim does not update their databases and does not synchronously send notifications.

### Implementation Order and Definition of Done

1. Define state transitions, DTO redaction, validators, indexes, retention policy, and evidence encryption/access controls.
2. Implement signed upload, submission, owner history, public status, moderator queue/history, review, and one-appeal enforcement.
3. Add service clients, transactional outbox, immutable audit records, and correlation logging.
4. Test unauthorized evidence access, invalid transitions, duplicate reviews/appeals, dependency outage, attachment rejection, concurrency, event idempotency, and public redaction.
5. The service is complete only when approval projections are event-driven and private proof never crosses a domain boundary.
