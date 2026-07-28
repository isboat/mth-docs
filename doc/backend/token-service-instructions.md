# Token Service Detailed Instructions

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
- **Communication**: REST APIs; optional Azure Service Bus for publishing token-related events (uses shared messaging patterns).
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

6. **POST /api/tokens/{tokenId}/like**
   - Description: Like a token.
   - Params: tokenId (path).
   - Response: Updated like count.
   - Auth: Required.

7. **GET /api/tokens/analytics/{tokenId}**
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
- **Claim Service**: Updates claim status on tokens; publishes `ClaimApprovedEvent` from shared library.
- **User Service**: Links creator profiles; listens for `UserUpdatedEvent` from shared library.
- **Social Service**: Pulls social proof data.
- **External APIs**: Fetch on-chain data periodically or on-demand.

## Implementation Guidance

### ASP.NET Core Setup
1. Create Web API project: `dotnet new webapi -n TokenService`.
2. Add packages: `MongoDB.Driver`, `HttpClient` for external APIs, `Azure.Messaging.ServiceBus` (optional).
3. Configure MongoDB in `appsettings.json`.
4. Add shared services, JWT authentication, and optional messaging:
   - `services.AddSharedServices(configuration);`
   - `services.AddJwtAuthentication(configuration);`
   - `services.AddMongoDb(connectionString, "MemeTokenHubDB");`
   - `services.AddServiceBusMessaging(configuration);` (optional)
   - `app.UseAuthentication();`
   - `app.UseAuthorization();`
5. Implement controllers, services, repositories, and optional event handlers.

### Key Classes
- `TokenController`: API endpoints.
- `TokenService`: Business logic (feeds, search).
- `TokenRepository`: MongoDB interactions.
- `TokenEventHandler` (optional): Handles events from shared library (e.g., `ClaimApprovedEvent`).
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
