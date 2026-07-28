# Token Service Detailed Instructions

## Repository, Solution, and Project Names

Create this service in its own GitHub repository. Use these names exactly so build automation, package references, and observability resource names remain predictable:

| Item | Required name |
| --- | --- |
| GitHub repository | `memetokenhub-token-service` |
| Solution | `MemeTokenHub.TokenService.sln` |
| API project | `src/MemeTokenHub.TokenService.Api/MemeTokenHub.TokenService.Api.csproj` |
| Unit tests | `tests/MemeTokenHub.TokenService.UnitTests/MemeTokenHub.TokenService.UnitTests.csproj` |
| Integration tests | `tests/MemeTokenHub.TokenService.IntegrationTests/MemeTokenHub.TokenService.IntegrationTests.csproj` |
| Contract tests | `tests/MemeTokenHub.TokenService.ContractTests/MemeTokenHub.TokenService.ContractTests.csproj` |
| MongoDB database | `MemeTokenHubTokens` |

Bootstrap the repository from its root:

```bash
dotnet new sln -n MemeTokenHub.TokenService
dotnet new webapi -n MemeTokenHub.TokenService.Api -o src/MemeTokenHub.TokenService.Api
dotnet new nunit -n MemeTokenHub.TokenService.UnitTests -o tests/MemeTokenHub.TokenService.UnitTests
dotnet new nunit -n MemeTokenHub.TokenService.IntegrationTests -o tests/MemeTokenHub.TokenService.IntegrationTests
dotnet new nunit -n MemeTokenHub.TokenService.ContractTests -o tests/MemeTokenHub.TokenService.ContractTests
dotnet sln MemeTokenHub.TokenService.sln add src/MemeTokenHub.TokenService.Api/MemeTokenHub.TokenService.Api.csproj tests/MemeTokenHub.TokenService.UnitTests/MemeTokenHub.TokenService.UnitTests.csproj tests/MemeTokenHub.TokenService.IntegrationTests/MemeTokenHub.TokenService.IntegrationTests.csproj tests/MemeTokenHub.TokenService.ContractTests/MemeTokenHub.TokenService.ContractTests.csproj
dotnet add tests/MemeTokenHub.TokenService.UnitTests/MemeTokenHub.TokenService.UnitTests.csproj reference src/MemeTokenHub.TokenService.Api/MemeTokenHub.TokenService.Api.csproj
dotnet add tests/MemeTokenHub.TokenService.IntegrationTests/MemeTokenHub.TokenService.IntegrationTests.csproj reference src/MemeTokenHub.TokenService.Api/MemeTokenHub.TokenService.Api.csproj
dotnet add tests/MemeTokenHub.TokenService.ContractTests/MemeTokenHub.TokenService.ContractTests.csproj reference src/MemeTokenHub.TokenService.Api/MemeTokenHub.TokenService.Api.csproj
dotnet add src/MemeTokenHub.TokenService.Api/MemeTokenHub.TokenService.Api.csproj package MemeTokenHub.Shared --version <pinned-version>
```

Do not add another service repository as a project reference or Git submodule. Consume `MemeTokenHub.Shared` from the private NuGet feed with a centrally pinned version, and communicate with other services only through versioned HTTP/event contracts. The API project may later be split into Domain, Application, and Infrastructure projects inside this same solution without changing the repository or solution name.

## Overview

The Token Service is a core microservice in the Meme Token Hub backend, focused on token discovery and metadata management. Based on the project overview and component diagram, it provides the centralized hub for browsing, searching, and exploring meme tokens, supporting both anonymous and authenticated users.

## Purpose and Responsibilities

The Token Service handles:
- Token metadata storage and retrieval (name, description, chain, contract address).
- Feed generation (trending, unclaimed, featured, newly created).
- Search, filtering, and sorting (by popularity, chain, category, claim status).
- Integration with external on-chain APIs for real-time data (e.g., price, holders).
- Social proof and community context (views, likes, comments).
- Analytics and reporting for token performance.

It enables public browsing and supports claim workflows by providing token details.

## Tech Stack

- **Framework**: ASP.NET Core API (Web API project).
- **Database**: MongoDB (document-based for flexible token data).
- **External APIs**: Integrate with blockchain explorers (e.g., Etherscan, Solscan) for on-chain data.
- **Communication**: REST APIs and Azure Service Bus for required outbox publishing and projection consumers (using shared messaging contracts).
- **Deployment**: Publish to Azure App Service or cloud VM.

## Data Models

### Token Document (MongoDB Collection: Tokens)

```json
{
  "_id": "ObjectId",
  "tokenId": "string", // Unique identifier
  "name": "string",
  "symbol": "string",
  "description": "string",
  "chain": "string", // e.g., "Ethereum", "Solana"
  "contractAddress": "string",
  "category": "string", // e.g., "Meme", "DeFi"
  "creatorId": "string", // Reference to User Service
  "status": "enum", // "Unclaimed", "Claimed", "Featured"
  "metadata": {
    "supply": "number",
    "price": "number", // From external API
    "marketCap": "number",
    "holders": "number"
  },
  "socialProof": {
    "views": "number",
    "likes": "number",
    "comments": ["string"],
    "trendingScore": "number"
  },
  "createdAt": "DateTime",
  "updatedAt": "DateTime",
  "isActive": "boolean"
}
```

### Feed Types
- Trending: Based on views/likes in last 24h.
- Unclaimed: status = "Unclaimed".
- Featured: status = "Featured".
- New: createdAt within last week.

## API Endpoints

Base URL: `/api/tokens`

### Endpoints

1. **GET /api/tokens**
   - Description: Fetch token list with pagination, search, filters, and sorting.
   - Query Params: search (string), chain (string), category (string), status (string), sortBy (popularity|createdAt), limit (int), offset (int).
   - Response: Array of token summaries.
   - Auth: Optional.

2. **GET /api/tokens/{tokenId}**
   - Description: Get detailed token info.
   - Params: tokenId (path).
   - Response: Full token document.
   - Auth: Optional.

3. **POST /api/tokens**
   - Description: Create new token (for creators).
   - Body: Token data.
   - Response: Created token.
   - Auth: Required (Creator role).

4. **PUT /api/tokens/{tokenId}**
   - Description: Update token metadata.
   - Params: tokenId (path).
   - Body: Updated fields.
   - Response: Updated token.
   - Auth: Required (Creator or Admin).

5. **GET /api/tokens/feeds/{type}**
   - Description: Get specific feed (trending, unclaimed, featured, new).
   - Params: type (path), limit (query).
   - Response: Array of tokens.
   - Auth: Optional.

6. **GET /api/tokens/analytics/{tokenId}**
   - Description: Get token analytics.
   - Params: tokenId (path).
   - Response: Analytics data.
   - Auth: Optional.

## Database Schema and Operations

- **Collection**: Tokens (MongoDB).
- **Indexes**: tokenId (unique), chain, category, status, createdAt, trendingScore.
- **Operations**: CRUD via MongoDB.Driver; async for performance.

## Integration with Other Services

- **API Gateway**: Routes public requests.
- **Claim Service**: Publishes `ClaimApproved`; Token consumes it to update its local verification projection.
- **User Service**: Publishes `UserUpdated`; Token stores only the public creator projection it needs.
- **Social Service**: Owns likes, follows, votes, and support and publishes events that update Token's local aggregates.
- **External APIs**: Fetch on-chain data periodically or on-demand.

## Implementation Guidance

### ASP.NET Core Setup
1. Create the named solution, API, and test projects with the repository bootstrap commands above.
2. Add packages: `MongoDB.Driver`, `HttpClient` for external APIs, `Azure.Messaging.ServiceBus`.
3. Configure MongoDB in `appsettings.json`.
4. Add shared services, JWT authentication, and messaging:
   - `services.AddSharedServices(configuration);`
   - `services.AddJwtAuthentication(configuration);`
   - `services.AddMongoDb(connectionString, "MemeTokenHubTokens");`
   - `services.AddServiceBusMessaging(configuration);`
   - `app.UseAuthentication();`
   - `app.UseAuthorization();`
5. Implement controllers, services, repositories, the transactional outbox, and projection event handlers.

### Key Classes
- `TokenController`: API endpoints.
- `TokenService`: Business logic (feeds, search).
- `TokenRepository`: MongoDB interactions.
- `TokenProjectionEventHandlers`: Idempotently handle `ClaimApproved`, `FollowChanged`, `KolSupportChanged`, and `TokenVoteChanged`.
- `ExternalApiService`: For blockchain data.

### Security
- Public endpoints for discovery.
- Auth for creation/updates.

### Testing
- Unit tests for logic.
- Integration tests for APIs and external calls.

### Deployment
- Publish: `dotnet publish -c Release`.
- Deploy to Azure App Service.

## Example Workflow

1. Anonymous user browses trending tokens: GET /api/tokens/feeds/trending.
2. Creator adds token: POST /api/tokens.
3. User searches: GET /api/tokens?search=meme.
4. Claim approved: Claim Service updates token status via API.

This spec enables an AI agent to build the Token Service with ASP.NET Core and MongoDB.
## Mission-Aligned Project Discovery Contract

The service must present every meme token as a community home, not only as a market-data record. Listings must be inexpensive and quick to create while still exposing provenance and moderation state.

### Token Model Additions

Add these fields to the Token document and public DTOs:

```json
{
  "logoUrl": "string",
  "bannerUrl": "string",
  "websiteUrl": "string",
  "socialLinks": [{ "platform": "string", "url": "string" }],
  "network": "string",
  "launchStatus": "Draft|Published|Suspended",
  "publishedAt": "DateTime",
  "community": {
    "followersCount": "number",
    "hotVotes": "number",
    "notVotes": "number",
    "sentimentScore": "number",
    "supportersCount": "number"
  }
}
```

`network` is the normalized chain/ecosystem used by filters (for example, Solana). URLs must be validated as HTTPS, media must be served from approved storage/CDN origins, and contract addresses must be unique per network. Drafts are visible only to their owners and moderators; public discovery returns `Published` records only. Preserve `publishedAt` as the authoritative launch/listing timestamp.

### Additional Endpoints

1. **POST /api/tokens/media/upload-url**
   - Create a short-lived signed upload for a logo or banner.
   - Body: `{ "fileName": "string", "contentType": "image/png", "assetType": "Logo|Banner" }`.
   - Response: `{ "uploadUrl": "string", "assetUrl": "string", "expiresAt": "DateTime" }`.
   - Auth: Required (Creator/Developer). Validate content type and size again when finalizing the token.

2. **POST /api/tokens/{tokenId}/publish**
   - Publish a validated draft and permanently set `publishedAt` on first publication.
   - Auth: Required (owner or Moderator).

3. **GET /api/tokens/by-creator/{userId}**
   - Return a creator/developer's published projects.
   - Query: `limit`, `offset`.
   - Auth: Optional.

4. **GET /api/tokens/networks**
   - Return supported networks and counts for discovery filters.
   - Auth: Optional.

5. **GET /api/tokens/{tokenId}/sentiment**
   - Return aggregate hot/not-hot votes, sentiment score, and time buckets used for transparent hype charts.
   - Query: `window=24h|7d|30d|all`.
   - Auth: Optional.

Existing list and feed endpoints must accept `network` and `creatorId` filters in addition to their documented parameters. Trending calculations must use explainable, abuse-resistant inputs (unique votes, follows, verified KOL support, and recency) rather than payment. Sponsored placement must be labelled and must not alter the organic score.

## Service Build Blueprint

Implement Token Service as the canonical project directory and discovery projection. Apply all platform conventions in `microservice-integration-instructions.md`.

### Components and Dependencies

- Separate draft/write DTOs, public summary/detail DTOs, network DTOs, and aggregate projection models. Never bind MongoDB documents directly in controllers.
- `MediaUploadService` issues restricted, expiring signed uploads; `ExternalChainClient` validates/fetches contract data; both use timeouts and circuit breakers.
- Validate project owner through User Service for create/publish. Do not read Users data directly.
- Publish `TokenPublished` from a transactional outbox. Consume `FollowChanged`, `KolSupportChanged`, `TokenVoteChanged`, and `ClaimApproved` idempotently to update denormalized counts/status.
- Social remains authoritative for engagement. Token endpoints return cached/projection values and their `updatedAt`, never independently mutate votes/support/follows.

### Implementation Order and Definition of Done

1. Implement schemas, indexes (`network + contractAddress` unique, publication/status/feed indexes), DTO validation, and draft ownership.
2. Add signed media flow, create/update/publish, detail/list/network/creator routes, then deterministic feed and sentiment queries.
3. Add outbox and projection consumers with replay/rebuild capability.
4. Test draft privacy, publish idempotency, URL/media validation, owner authorization, unique contracts, pagination, organic-versus-sponsored ranking, stale/out-of-order events, and external-chain failure.
5. The service is complete when it can rebuild social aggregates from events and operate without access to Social or User databases.
