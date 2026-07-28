# Social Service Detailed Instructions

## Repository, Solution, and Project Names

Create this service in its own GitHub repository. Use these names exactly so build automation, package references, and observability resource names remain predictable:

| Item | Required name |
| --- | --- |
| GitHub repository | `memetokenhub-social-service` |
| Solution | `MemeTokenHub.SocialService.sln` |
| API project | `src/MemeTokenHub.SocialService.Api/MemeTokenHub.SocialService.Api.csproj` |
| Unit tests | `tests/MemeTokenHub.SocialService.UnitTests/MemeTokenHub.SocialService.UnitTests.csproj` |
| Integration tests | `tests/MemeTokenHub.SocialService.IntegrationTests/MemeTokenHub.SocialService.IntegrationTests.csproj` |
| Contract tests | `tests/MemeTokenHub.SocialService.ContractTests/MemeTokenHub.SocialService.ContractTests.csproj` |
| MongoDB database | `MemeTokenHubSocial` |

Bootstrap the repository from its root:

```bash
dotnet new sln -n MemeTokenHub.SocialService
dotnet new webapi -n MemeTokenHub.SocialService.Api -o src/MemeTokenHub.SocialService.Api
dotnet new nunit -n MemeTokenHub.SocialService.UnitTests -o tests/MemeTokenHub.SocialService.UnitTests
dotnet new nunit -n MemeTokenHub.SocialService.IntegrationTests -o tests/MemeTokenHub.SocialService.IntegrationTests
dotnet new nunit -n MemeTokenHub.SocialService.ContractTests -o tests/MemeTokenHub.SocialService.ContractTests
dotnet sln MemeTokenHub.SocialService.sln add src/MemeTokenHub.SocialService.Api/MemeTokenHub.SocialService.Api.csproj tests/MemeTokenHub.SocialService.UnitTests/MemeTokenHub.SocialService.UnitTests.csproj tests/MemeTokenHub.SocialService.IntegrationTests/MemeTokenHub.SocialService.IntegrationTests.csproj tests/MemeTokenHub.SocialService.ContractTests/MemeTokenHub.SocialService.ContractTests.csproj
dotnet add tests/MemeTokenHub.SocialService.UnitTests/MemeTokenHub.SocialService.UnitTests.csproj reference src/MemeTokenHub.SocialService.Api/MemeTokenHub.SocialService.Api.csproj
dotnet add tests/MemeTokenHub.SocialService.IntegrationTests/MemeTokenHub.SocialService.IntegrationTests.csproj reference src/MemeTokenHub.SocialService.Api/MemeTokenHub.SocialService.Api.csproj
dotnet add tests/MemeTokenHub.SocialService.ContractTests/MemeTokenHub.SocialService.ContractTests.csproj reference src/MemeTokenHub.SocialService.Api/MemeTokenHub.SocialService.Api.csproj
dotnet add src/MemeTokenHub.SocialService.Api/MemeTokenHub.SocialService.Api.csproj package MemeTokenHub.Shared --version <pinned-version>
```

Do not add another service repository as a project reference or Git submodule. Consume `MemeTokenHub.Shared` from the private NuGet feed with a centrally pinned version, and communicate with other services only through versioned HTTP/event contracts. The API project may later be split into Domain, Application, and Infrastructure projects inside this same solution without changing the repository or solution name.

## Overview

The Social Service manages community interactions and social features for Meme Token Hub. Based on the project overview and component diagram, it enables creators and collectors to connect, follow each other, and engage with the platform through activity streams, leaderboards, and reputation systems.

## Purpose and Responsibilities

The Social Service handles:
- Follow/unfollow relationships between users.
- Activity streams and user engagement tracking.
- Leaderboards and reputation badges based on contributor activity.
- Personalized recommendation feeds for token discovery.
- Social proof updates (likes, comments, shares).
- Community interactions on token pages.

It powers the "Creator and Collector Connection" feature of the platform.

## Tech Stack

- **Framework**: ASP.NET Core API.
- **Database**: MongoDB.
- **Communication**: REST APIs; Azure Service Bus for publishing activity events (uses shared event contracts).
- **Deployment**: Azure App Service.

## Data Models

### Follow Document (MongoDB Collection: Follows)

```json
{
  "_id": "ObjectId",
  "followId": "string",
  "followerId": "string", // User following
  "followingId": "string", // User being followed
  "createdAt": "DateTime"
}
```

### Activity Document (MongoDB Collection: Activities)

```json
{
  "_id": "ObjectId",
  "activityId": "string",
  "userId": "string",
  "type": "enum", // "ClaimSubmitted", "TokenPublished", "UserFollowed"
  "description": "string",
  "targetId": "string", // Token or User ID
  "createdAt": "DateTime"
}
```

### Reputation Document (MongoDB Collection: Reputations)

```json
{
  "_id": "ObjectId",
  "userId": "string",
  "score": "number",
  "badges": ["string"], // e.g., "TopCreator", "ActiveCollector"
  "claimsApproved": "number",
  "tokensPublished": "number",
  "followersCount": "number",
  "updatedAt": "DateTime"
}
```

### Engagement Document (MongoDB Collection: Engagements)

```json
{
  "_id": "ObjectId",
  "engagementId": "string",
  "userId": "string",
  "tokenId": "string",
  "type": "enum", // "Like", "Comment", "Share"
  "content": "string", // For comments
  "createdAt": "DateTime"
}
```

## API Endpoints

Base URL: `/api/social`

### Follow Endpoints

1. **POST /api/social/follow**
   - Follow a user.
   - Body: { "followingId": "string" }.
   - Auth: Required.

2. **POST /api/social/unfollow**
   - Unfollow a user.
   - Body: { "followingId": "string" }.
   - Auth: Required.

3. **GET /api/social/followers/{userId}**
   - Get user's followers.
   - Query: limit, offset.
   - Auth: Optional.

4. **GET /api/social/following/{userId}**
   - Get users that a user is following.
   - Query: limit, offset.
   - Auth: Optional.

### Activity and Feed Endpoints

5. **GET /api/social/feed/{userId}**
   - Get personalized activity feed.
   - Query: limit, offset.
   - Auth: Required.

6. **GET /api/social/activities/{userId}**
   - Get user's activity history.
   - Query: limit, offset.
   - Auth: Optional.

7. **POST /api/social/activities**
   - Create activity (internal).
   - Body: Activity data.
   - Auth: Internal.

### Leaderboards and Reputation

8. **GET /api/social/leaderboard/creators**
   - Get top creators by reputation.
   - Query: limit.
   - Auth: Optional.

9. **GET /api/social/leaderboard/collectors**
   - Get top collectors by reputation.
   - Query: limit.
   - Auth: Optional.

10. **GET /api/social/reputation/{userId}**
    - Get user's reputation and badges.
    - Auth: Optional.

### Engagement Endpoints

11. **POST /api/social/tokens/{tokenId}/like**
    - Like a token.
    - Auth: Required.

12. **POST /api/social/tokens/{tokenId}/comment**
    - Comment on a token.
    - Body: { "content": "string" }.
    - Auth: Required.

13. **GET /api/social/tokens/{tokenId}/engagement**
    - Get token engagement (likes, comments).
    - Auth: Optional.

## Database Schema and Operations

- **Collections**: Follows, Activities, Reputations, Engagements.
- **Indexes**: followerId, followingId, userId, tokenId, createdAt, score.
- **Operations**: CRUD via MongoDB.Driver; async for performance.

## Integration with Other Services

- **User Service**: Link follower/following data; update reputation scores; listens for `UserUpdatedEvent` from shared library.
- **Token Service**: Track token engagement metrics.
- **Notification Service**: Publishes custom activity events for follows, comments, badges based on shared messaging patterns.
- **Claim Service**: Track claimed tokens for reputation.

## Implementation Guidance

### ASP.NET Core Setup
1. Create the named solution, API, and test projects with the repository bootstrap commands above.
2. Add packages: `MongoDB.Driver`, `Azure.Messaging.ServiceBus`.
3. Configure MongoDB in `appsettings.json`.
4. Add shared services, JWT authentication, and messaging:
   - `services.AddSharedServices(configuration);`
   - `services.AddJwtAuthentication(configuration);`
   - `services.AddMongoDb(connectionString, "MemeTokenHubSocial");`
   - `services.AddServiceBusMessaging(configuration);`
   - `app.UseAuthentication();`
   - `app.UseAuthorization();`
5. Implement controllers, services, repositories, and activity event publishers.

### Key Classes
- `SocialController`: API endpoints.
- `SocialService`: Business logic (follows, feeds, leaderboards).
- `ReputationService`: Calculate blish activity events using shared messaging patterns.
- `SocialRepository : BaseRepository<SocialActivity>`: MongoDB interactions.
- `ActivityEventPublisher`: Publishes custom activity events to Azure Service Bus following `IEventMessage` pattern from shared library
- `SocialRepository : BaseRepository<SocialActivity>`: MongoDB interactions.

### Security
- Use shared JWT validation from the shared library for protected endpoints.
- Add `services.AddSharedServices(configuration);` and `services.AddJwtAuthentication(configuration);` in `Program.cs` / `Startup.cs`.
- Role-based access for reputation updates.
- Protect write and user-specific routes with `[Authorize]`.

#### JWT Validation
- Use shared `AuthExtensions.AddJwtAuthentication(...)` to configure `TokenValidationParameters`.
- Example settings:
  - `ValidateIssuerSigningKey = true`
  - `IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(configuration["Jwt:SecretKey"]))`
  - `ValidateIssuer = true`
  - `ValidIssuer = configuration["Jwt:Issuer"]`
  - `ValidateAudience = true`
  - `ValidAudience = configuration["Jwt:Audience"]`
  - `ValidateLifetime = true`

#### Implementation
- Add JWT bearer authentication with the shared library helper in `Program.cs` / `Startup.cs`.
- Protect write and user-specific routes with `[Authorize]`.
- Use claims from the validated token to identify the user and role:
  - `User.FindFirst(ClaimTypes.NameIdentifier)` for user ID
  - `User.IsInRole("Creator")` for role checks
- Return `401 Unauthorized` for invalid or missing tokens and `403 Forbidden` for invalid role access.

### Testing
- Unit tests for service logic.
- Integration tests for APIs and MongoDB.

### Deployment
- Publish: `dotnet publish -c Release`.
- Deploy to Azure App Service.

## Example Workflow

1. User follows creator: POST /api/social/follow.
2. Creator publishes token: Create activity, emit event to Notification Service.
3. User views feed: GET /api/social/feed/{userId} returns personalized activities.
4. Leaderboard updated: Reputation Service calculates scores.
5. User likes token: POST /api/social/tokens/{tokenId}/like, update engagement metrics.

## Reputation Calculation

- Points for publishing tokens: +50.
- Points for approved claims: +10.
- Points per follower: +1.
- Badges awarded at thresholds (e.g., TopCreator at 500 points).

This spec enables an AI agent to build the Social Service.
## Mission-Aligned Community, Support, and Sentiment Contract

The Social Service is the source of truth for fans tracking people, projects, and networks; KOLs timestamping public support; community voting; and influencer content. Social actions must be public and auditable where appropriate without exposing private follower data or enabling vote manipulation.

### Model Additions

- Extend follows with `targetType` (`User`, `Token`, or `Network`) and `targetId`. Enforce one active relationship per follower/target.
- Add `TokenSupport` with `supportId`, `kolUserId`, `tokenId`, optional `statement`, `createdAt`, and optional `withdrawnAt`. Never rewrite `createdAt`; withdrawal is a separate timestamp so historical support is not misleading.
- Add `Vote` with `userId`, `tokenId`, `value` (`Hot` or `NotHot`), and timestamps. Enforce one current vote per user/token and retain changes for abuse review.
- Add `Post` with `postId`, `authorId`, optional `tokenId`, `content`, `mediaUrls`, `access` (`Public` or `Subscribers`), timestamps, and moderation status.

### Additional Endpoints

1. **POST /api/social/follows**
   - Follow a user/KOL, token project, or network.
   - Body: `{ "targetType": "User|Token|Network", "targetId": "string" }`.
   - Auth: Required.

2. **DELETE /api/social/follows/{targetType}/{targetId}**
   - Stop following the selected target using the current JWT identity.
   - Auth: Required.

3. **GET /api/social/follows/me**
   - Return the current user's tracked people, projects, and networks.
   - Query: `targetType`, `limit`, `offset`.
   - Auth: Required.

4. **POST /api/social/tokens/{tokenId}/support**
   - Create a timestamped KOL endorsement.
   - Body: `{ "statement": "string" }`.
   - Auth: Required (KOL/Creator with verified social identity).

5. **DELETE /api/social/tokens/{tokenId}/support**
   - Withdraw current KOL support without deleting its historical timestamp.
   - Auth: Required (support owner).

6. **GET /api/social/tokens/{tokenId}/supporters**
   - Return active and, when requested, withdrawn timestamped KOL support.
   - Query: `includeWithdrawn=false`, `limit`, `offset`.
   - Auth: Optional.

7. **POST /api/social/tokens/{tokenId}/vote**
   - Cast or replace the current user's sentiment vote.
   - Body: `{ "value": "Hot|NotHot" }`.
   - Auth: Required.

8. **DELETE /api/social/tokens/{tokenId}/vote**
   - Remove the current user's active vote.
   - Auth: Required.

9. **GET /api/social/tokens/{tokenId}/vote**
   - Return aggregate counts plus the authenticated viewer's vote when available.
   - Auth: Optional.

10. **POST /api/social/posts**
    - Publish KOL/developer insight or project/community content.
    - Body: `{ "tokenId": "string?", "content": "string", "mediaUrls": [], "access": "Public|Subscribers" }`.
    - Auth: Required (KOL/Creator/Developer).

11. **PUT /api/social/posts/{postId}** and **DELETE /api/social/posts/{postId}**
    - Edit or remove owned content; moderators may remove policy-violating content.
    - Auth: Required (owner or Moderator).

12. **GET /api/social/posts/{postId}**
    - Return a post when the viewer satisfies its access policy.
    - Auth: Optional for public posts; required entitlement for subscriber posts.

13. **GET /api/social/posts**
    - Public/content feed.
    - Query: `authorId`, `tokenId`, `access`, `limit`, `offset`.
    - Auth: Optional; subscriber content requires authentication and entitlement.

The existing `/follow` and `/unfollow` user-only endpoints remain compatibility aliases for `targetType=User`. Social Service is the sole browser-facing authority for likes, comments, votes, follows, and KOL support; Token Service stores only denormalized aggregate projections. Emit events after each accepted action so feeds, token aggregates, and notifications converge.

### Trust and Safety

Rate-limit writes, prevent self-follow farming, flag coordinated voting, sanitize post/comment content, and give moderators an audit trail. Verified badges and support timestamps must be server-derived. Clearly label subscriber content and sponsorships; purchasing access must never boost organic sentiment or reputation.

## Service Build Blueprint

Implement Social Service as the authoritative community-interaction bounded context. Follow `microservice-integration-instructions.md`; do not duplicate canonical user, project, or entitlement state.

### Components and Dependencies

- Split follow, engagement, support, vote, post, feed, and reputation logic into domain services with their own repositories and indexes.
- Use User and Token REST clients to validate targets and KOL/developer capabilities on writes. Use Payment's entitlement decision endpoint for subscriber content; cache positive decisions only for a short bounded duration.
- Store minimal User/Token public projections from events for feed rendering. Treat them as display caches, not authorization sources.
- Emit `FollowChanged`, `KolSupportChanged`, `TokenVoteChanged`, and `PostPublished` through the outbox. Notification and Token consume these; Social never writes their databases.
- Make follow/support/vote writes idempotent by current subject and target. Preserve support/vote history needed for audit and abuse analysis.

### Implementation Order and Definition of Done

1. Implement compound unique indexes and DTO validators for follows, likes, votes, support, comments, and posts.
2. Add authenticated writes, public reads, capability/ownership policies, content-access decisions, pagination, and moderation states.
3. Add feeds/reputation projections, transactional outbox, consumer deduplication, and replay tools.
4. Test duplicate actions, vote replacement/removal, immutable support timestamps, withdrawn support, missing targets, entitlement denial, self-farming controls, rate limits, sanitization, event ordering, and dependency outages.
5. The service is complete when Token aggregates and Notification side effects are event-driven and no other service writes Social collections.
