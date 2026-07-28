# Notification Service Detailed Instructions

## Repository, Solution, and Project Names

Create this service in its own GitHub repository. Use these names exactly so build automation, package references, and observability resource names remain predictable:

| Item | Required name |
| --- | --- |
| GitHub repository | `memetokenhub-notification-service` |
| Solution | `MemeTokenHub.NotificationService.sln` |
| API project | `src/MemeTokenHub.NotificationService.Api/MemeTokenHub.NotificationService.Api.csproj` |
| Unit tests | `tests/MemeTokenHub.NotificationService.UnitTests/MemeTokenHub.NotificationService.UnitTests.csproj` |
| Integration tests | `tests/MemeTokenHub.NotificationService.IntegrationTests/MemeTokenHub.NotificationService.IntegrationTests.csproj` |
| Contract tests | `tests/MemeTokenHub.NotificationService.ContractTests/MemeTokenHub.NotificationService.ContractTests.csproj` |
| MongoDB database | `MemeTokenHubNotifications` |

Bootstrap the repository from its root:

```bash
dotnet new sln -n MemeTokenHub.NotificationService
dotnet new webapi -n MemeTokenHub.NotificationService.Api -o src/MemeTokenHub.NotificationService.Api
dotnet new nunit -n MemeTokenHub.NotificationService.UnitTests -o tests/MemeTokenHub.NotificationService.UnitTests
dotnet new nunit -n MemeTokenHub.NotificationService.IntegrationTests -o tests/MemeTokenHub.NotificationService.IntegrationTests
dotnet new nunit -n MemeTokenHub.NotificationService.ContractTests -o tests/MemeTokenHub.NotificationService.ContractTests
dotnet sln MemeTokenHub.NotificationService.sln add src/MemeTokenHub.NotificationService.Api/MemeTokenHub.NotificationService.Api.csproj tests/MemeTokenHub.NotificationService.UnitTests/MemeTokenHub.NotificationService.UnitTests.csproj tests/MemeTokenHub.NotificationService.IntegrationTests/MemeTokenHub.NotificationService.IntegrationTests.csproj tests/MemeTokenHub.NotificationService.ContractTests/MemeTokenHub.NotificationService.ContractTests.csproj
dotnet add tests/MemeTokenHub.NotificationService.UnitTests/MemeTokenHub.NotificationService.UnitTests.csproj reference src/MemeTokenHub.NotificationService.Api/MemeTokenHub.NotificationService.Api.csproj
dotnet add tests/MemeTokenHub.NotificationService.IntegrationTests/MemeTokenHub.NotificationService.IntegrationTests.csproj reference src/MemeTokenHub.NotificationService.Api/MemeTokenHub.NotificationService.Api.csproj
dotnet add tests/MemeTokenHub.NotificationService.ContractTests/MemeTokenHub.NotificationService.ContractTests.csproj reference src/MemeTokenHub.NotificationService.Api/MemeTokenHub.NotificationService.Api.csproj
dotnet add src/MemeTokenHub.NotificationService.Api/MemeTokenHub.NotificationService.Api.csproj package MemeTokenHub.Shared --version <pinned-version>
```

Do not add another service repository as a project reference or Git submodule. Consume `MemeTokenHub.Shared` from the private NuGet feed with a centrally pinned version, and communicate with other services only through versioned HTTP/event contracts. The API project may later be split into Domain, Application, and Infrastructure projects inside this same solution without changing the repository or solution name.

## Overview

The Notification Service handles event-driven notifications for Meme Token Hub. Based on the project overview and component diagram, it sends alerts for claim approvals, new tokens, and social activity.

## Purpose and Responsibilities

The Notification Service handles:
- Sending in-app, push, and email notifications.
- Managing user preferences for notifications.
- Listening to events from other services.
- Tracking delivery status.

It enhances user engagement with timely alerts.

## Tech Stack

- **Framework**: ASP.NET Core API.
- **Database**: MongoDB.
- **Messaging**: Azure Service Bus for event listening (uses shared `IEventMessage` contracts from shared library).
- **External**: Email/SMS providers for delivery.
- **Deployment**: Azure App Service.

## Data Models

### Notification Document (MongoDB Collection: Notifications)

```json
{
  "_id": "ObjectId",
  "notificationId": "string",
  "userId": "string",
  "type": "enum", // "ClaimApproval", "NewToken", "Follower"
  "message": "string",
  "channels": ["string"], // "InApp", "Email", "Push"
  "status": "enum", // "Sent", "Delivered", "Failed"
  "sentAt": "DateTime",
  "deliveredAt": "DateTime"
}
```

### UserPreferences Document

```json
{
  "_id": "ObjectId",
  "userId": "string",
  "emailEnabled": "boolean",
  "pushEnabled": "boolean",
  "inAppEnabled": "boolean"
}
```

## API Endpoints

Base URL: `/api/notifications`

1. **POST /api/notifications/send**
   - Send notification.
   - Body: Notification data.
   - Auth: Internal.

2. **GET /api/notifications/{userId}**
   - Get user's notifications.
   - Auth: Required.

3. **PUT /api/notifications/{userId}/preferences**
   - Update preferences.
   - Body: Preferences.
   - Auth: Required.

## Database Schema and Operations

- **Collections**: Notifications, UserPreferences.
- **Indexes**: userId, type, sentAt.

## Integration with Other Services

- **Claim Service**: Listens for `ClaimApprovedEvent` from shared library.
- **Social Service**: Listens for activity events.
- **User Service**: Listens for `UserUpdatedEvent` from shared library; queries preferences.

## Implementation Guidance

### ASP.NET Core Setup
1. Create Web API project.
2. Add packages: `MongoDB.Driver`, `Azure.Messaging.ServiceBus`.
3. Configure MongoDB in `appsettings.json`.
4. Add shared services, JWT authentication, and messaging:
   - `services.AddSharedServices(configuration);`
   - `services.AddJwtAuthentication(configuration);`
   - `services.AddMongoDb(connectionString, "MemeTokenHubNotifications");`
   - `services.AddServiceBusMessaging(configuration);`
   - `app.UseAuthentication();`
   - `app.UseAuthorization();`
5. Implement event handlers for shared library event contracts, controllers, services, repositories.

### Key Classes
- `NotificationController`
- `NotificationService`
- `ClaimApprovedEventHandler`: Handles `ClaimApprovedEvent` from shared library
- `UserUpdatedEventHandler`: Handles `UserUpdatedEvent` from shared library
- `EventListenerService`: Bootstraps Azure Service Bus processors for shared event contracts.
- `NotificationRepository : BaseRepository<Notification>`
- `EventHandler` for Azure Service Bus.

### Security
- Use shared JWT validation from the shared library for protected notification endpoints.
- Protect user notification queries and preference updates with `[Authorize]`.

### Testing
- Mock events for tests.

### Deployment
- Publish to Azure App Service.

## Example Workflow

1. Claim Service publishes `ClaimApproved` to Azure Service Bus through its outbox.
2. Notification Service's claim-approved handler processes the event idempotently.
3. Handler retrieves user preferences from MongoDB.
4. Notification sent via Email/SMS based on preferences.

## Event Handling

The Notification Service listens to events from the shared library:

```csharp
// In ClaimApprovedEventHandler
public async Task HandleClaimApprovedEventAsync(ClaimApprovedEvent @event)
{
  // Fetch user preferences
  var preferences = await _notificationRepository.GetUserPreferencesAsync(@event.UserId);
  
  // Create notification based on event
  var notification = new Notification
  {
    UserId = @event.UserId,
    Type = "ClaimApproval",
    Message = $"Your claim for token {@event.TokenId} has been approved!",
    Channels = GetEnabledChannels(preferences)
  };
  
  // Send notification via configured channels
  await SendNotificationAsync(notification);
}
```

1. Claim approved: Claim Service emits event.
2. Notification Service listens, sends alert based on user preferences.

This spec enables an AI agent to build the Notification Service.
## Mission-Aligned Notification Contract

Notifications help fans track KOLs, projects, and networks without becoming spam. Add types for `ProjectPublished`, `KolSupportedToken`, `NewFollower`, `NewPost`, `VoteMilestone`, `Subscription`, and verification/claim updates. Preferences must support per-event-type and per-channel settings plus a digest frequency.

### Additional Endpoints

1. **GET /api/notifications/me**
   - Paginated notifications for the JWT subject.
   - Query: `unreadOnly`, `limit`, `offset`.
   - Auth: Required.

2. **GET /api/notifications/me/preferences**
   - Return event/channel preferences and digest frequency.
   - Auth: Required.

3. **PUT /api/notifications/me/preferences**
   - Update allow-listed event/channel preferences.
   - Auth: Required.

4. **PUT /api/notifications/{notificationId}/read**
   - Mark one owned in-app notification read.
   - Auth: Required.

5. **PUT /api/notifications/read-all**
   - Mark the current user's in-app notifications read.
   - Auth: Required.

Prefer these subject-derived `me` routes in new clients; retain user-ID routes as compatibility routes that enforce path ID equals JWT subject. Batch high-volume vote activity into milestones/digests, honor unfollows and opt-outs immediately, and never allow the browser to call `/send`.

## Service Build Blueprint

Implement Notification Service as an event consumer and delivery bounded context. Apply `microservice-integration-instructions.md`; source services must never call notification delivery in their request path.

### Components and Dependencies

- Separate inbox records, preferences, templates, delivery attempts, and consumer checkpoints. Use provider adapters for email/push/SMS.
- Consume `TokenPublished`, `FollowChanged`, `KolSupportChanged`, `TokenVoteChanged`, `PostPublished`, `ClaimApproved`, `UserUpdated`, and `PaymentConfirmed` with event-ID deduplication.
- Resolve recipients from local follow/preference projections populated by events or bounded Social/User reads. Do not query other databases.
- Template selection is keyed by event type/schema version and produces channel-safe content. Batch noisy vote events and suppress delivery immediately after an opt-out.
- `/send` is service-authenticated only and reserved for operational use cases not represented by integration events.

### Implementation Order and Definition of Done

1. Implement preference/inbox DTOs, ownership policies, indexes, read state, and `/me` routes.
2. Add event consumers, recipient resolution, templates, delivery queue, provider adapters, retry/dead-letter handling, and status updates.
3. Add deduplication, digest scheduling, opt-out suppression, provider webhook handling, and retention cleanup.
4. Test duplicate/out-of-order events, disabled channels, read ownership, provider timeout/failure, poison messages, digest batching, PII-safe logs, and replay.
5. The service is complete when producer requests succeed even while Notification is unavailable and queued events deliver after recovery.
