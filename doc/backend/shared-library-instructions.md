# Shared Library Detailed Instructions

## Repository, Solution, Project, and Package Names

The shared library has its own GitHub repository and release lifecycle. Use these names exactly:

| Item | Required name |
| --- | --- |
| GitHub repository | `memetokenhub-shared` |
| Solution | `MemeTokenHub.Shared.sln` |
| Library project | `src/MemeTokenHub.Shared/MemeTokenHub.Shared.csproj` |
| Unit tests | `tests/MemeTokenHub.Shared.UnitTests/MemeTokenHub.Shared.UnitTests.csproj` |
| Package ID | `MemeTokenHub.Shared` |

Bootstrap the repository from its root:

```bash
dotnet new sln -n MemeTokenHub.Shared
dotnet new classlib -n MemeTokenHub.Shared -o src/MemeTokenHub.Shared
dotnet new nunit -n MemeTokenHub.Shared.UnitTests -o tests/MemeTokenHub.Shared.UnitTests
dotnet sln MemeTokenHub.Shared.sln add src/MemeTokenHub.Shared/MemeTokenHub.Shared.csproj tests/MemeTokenHub.Shared.UnitTests/MemeTokenHub.Shared.UnitTests.csproj
dotnet add tests/MemeTokenHub.Shared.UnitTests/MemeTokenHub.Shared.UnitTests.csproj reference src/MemeTokenHub.Shared/MemeTokenHub.Shared.csproj
```

CI must test, pack, and publish `MemeTokenHub.Shared` to a private NuGet feed using semantic versions. Service repositories consume a pinned package version; they must not use project references, Git submodules, copied source files, or a shared checkout. Keep backward-compatible event contracts during rolling upgrades and never place service-specific domain logic in this package.

## Overview

The Shared Library (`MemeTokenHub.Shared`) is a .NET class library project that contains reusable code across all microservices (User, Token, Claim, Social, Payment, Notification). It eliminates code duplication and ensures consistency in DTOs, error handling, JWT utilities, and MongoDB configuration.

## Purpose and Responsibilities

The Shared Library provides:
- Common DTOs (Data Transfer Objects) for entities.
- Shared exception handling and custom exceptions.
- JWT token validation and generation helpers.
- Base repository class for MongoDB operations.
- Logging utilities and interfaces.
- Constants, enums, and configuration helpers.
- Extension methods for common operations.

## Project Setup

1. From the shared-library repository root, add required packages to the named library project:
   ```
   dotnet add src/MemeTokenHub.Shared/MemeTokenHub.Shared.csproj package MongoDB.Driver
   dotnet add src/MemeTokenHub.Shared/MemeTokenHub.Shared.csproj package System.IdentityModel.Tokens.Jwt
   dotnet add src/MemeTokenHub.Shared/MemeTokenHub.Shared.csproj package Microsoft.Extensions.Logging
   dotnet add src/MemeTokenHub.Shared/MemeTokenHub.Shared.csproj package Microsoft.Extensions.Configuration
   ```

2. Pack and publish a semantic version from CI. In each independent service repository, install that exact version from the private feed:
   ```
   dotnet add <service-api.csproj> package MemeTokenHub.Shared --version <pinned-version>
   ```

## Core Components

### 1. DTOs (Folder: `Dtos`)

**User DTOs**
```csharp
public class UserDto
{
  public string UserId { get; set; }
  public string Username { get; set; }
  public string Email { get; set; }
  public string WalletAddress { get; set; }
  public string Role { get; set; } // "Authenticated", "Creator", etc.
  public DateTime CreatedAt { get; set; }
}

public class CreateUserDto
{
  public string Username { get; set; }
  public string Email { get; set; }
  public string WalletAddress { get; set; }
}

public class UpdateUserDto
{
  public string Username { get; set; }
  public string Bio { get; set; }
  public string AvatarUrl { get; set; }
}
```

**Token DTOs**
```csharp
public class TokenDto
{
  public string TokenId { get; set; }
  public string Name { get; set; }
  public string Symbol { get; set; }
  public string Chain { get; set; }
  public string ContractAddress { get; set; }
  public string Status { get; set; } // "Unclaimed", "Claimed"
  public decimal Price { get; set; }
  public DateTime CreatedAt { get; set; }
}

public class CreateTokenDto
{
  public string Name { get; set; }
  public string Symbol { get; set; }
  public string Description { get; set; }
  public string Chain { get; set; }
  public string ContractAddress { get; set; }
}
```

**Claim DTOs**
```csharp
public class ClaimDto
{
  public string ClaimId { get; set; }
  public string UserId { get; set; }
  public string TokenId { get; set; }
  public string Status { get; set; } // "Pending", "Approved", "Rejected"
  public string Description { get; set; }
  public DateTime SubmittedAt { get; set; }
}

public class CreateClaimDto
{
  public string TokenId { get; set; }
  public string Description { get; set; }
  public List<string> Attachments { get; set; }
}

public class ReviewClaimDto
{
  public string Status { get; set; } // "Approved", "Rejected"
  public string Notes { get; set; }
}
```

**Social DTOs**
```csharp
public class FollowDto
{
  public string FollowerId { get; set; }
  public string FollowingId { get; set; }
  public DateTime CreatedAt { get; set; }
}

public class ActivityDto
{
  public string ActivityId { get; set; }
  public string UserId { get; set; }
  public string Type { get; set; }
  public string Description { get; set; }
  public DateTime CreatedAt { get; set; }
}

public class ReputationDto
{
  public string UserId { get; set; }
  public int Score { get; set; }
  public List<string> Badges { get; set; }
}
```

**Payment DTOs**
```csharp
public class PaymentDto
{
  public string PaymentId { get; set; }
  public string UserId { get; set; }
  public string TokenId { get; set; }
  public decimal Amount { get; set; }
  public string Status { get; set; } // "Completed", "Failed"
  public DateTime CreatedAt { get; set; }
}

public class CreateCheckoutDto
{
  public string TokenId { get; set; }
  public decimal Amount { get; set; }
}
```

### 2. Exceptions (Folder: `Exceptions`)

```csharp
public class MemeTokenHubException : Exception
{
  public string Code { get; set; }
  
  public MemeTokenHubException(string message, string code = "UNKNOWN_ERROR") 
    : base(message)
  {
    Code = code;
  }
}

public class NotFoundException : MemeTokenHubException
{
  public NotFoundException(string resource, string id)
    : base($"{resource} with id {id} not found", "NOT_FOUND") { }
}

public class UnauthorizedException : MemeTokenHubException
{
  public UnauthorizedException(string message = "Unauthorized")
    : base(message, "UNAUTHORIZED") { }
}

public class ForbiddenException : MemeTokenHubException
{
  public ForbiddenException(string message = "Access forbidden")
    : base(message, "FORBIDDEN") { }
}

public class ValidationException : MemeTokenHubException
{
  public List<string> Errors { get; set; }
  
  public ValidationException(List<string> errors)
    : base("Validation failed", "VALIDATION_ERROR")
  {
    Errors = errors;
  }
}
```

### 3. Constants and Enums (Folder: `Constants`)

```csharp
public static class UserRoles
{
  public const string Anonymous = "Anonymous";
  public const string Authenticated = "Authenticated";
  public const string Creator = "Creator";
  public const string Collector = "Collector";
  public const string Moderator = "Moderator";
}

public static class ClaimStatus
{
  public const string Pending = "Pending";
  public const string Approved = "Approved";
  public const string Rejected = "Rejected";
}

public static class TokenStatus
{
  public const string Unclaimed = "Unclaimed";
  public const string Claimed = "Claimed";
  public const string Featured = "Featured";
}

public static class PaymentStatus
{
  public const string Pending = "Pending";
  public const string Completed = "Completed";
  public const string Failed = "Failed";
}

public static class ActivityType
{
  public const string ClaimSubmitted = "ClaimSubmitted";
  public const string TokenPublished = "TokenPublished";
  public const string UserFollowed = "UserFollowed";
}
```

### 4. JWT Utilities (Folder: `Auth`)

```csharp
public interface ITokenService
{
  string GenerateToken(string userId, string role, int expirationMinutes = 60);
  ClaimsPrincipal ValidateToken(string token);
}

public class JwtTokenService : ITokenService
{
  private readonly IConfiguration _configuration;
  
  public JwtTokenService(IConfiguration configuration)
  {
    _configuration = configuration;
  }
  
  public string GenerateToken(string userId, string role, int expirationMinutes = 60)
  {
    var key = new SymmetricSecurityKey(
      Encoding.UTF8.GetBytes(_configuration["Jwt:SecretKey"]));
    var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
    
    var claims = new[]
    {
      new Claim(ClaimTypes.NameIdentifier, userId),
      new Claim(ClaimTypes.Role, role)
    };
    
    var token = new JwtSecurityToken(
      issuer: _configuration["Jwt:Issuer"],
      audience: _configuration["Jwt:Audience"],
      claims: claims,
      expires: DateTime.UtcNow.AddMinutes(expirationMinutes),
      signingCredentials: creds
    );
    
    return new JwtSecurityTokenHandler().WriteToken(token);
  }
  
  public ClaimsPrincipal ValidateToken(string token)
  {
    var key = new SymmetricSecurityKey(
      Encoding.UTF8.GetBytes(_configuration["Jwt:SecretKey"]));
    
    try
    {
      var principal = new JwtSecurityTokenHandler().ValidateToken(token,
        new TokenValidationParameters
        {
          ValidateIssuerSigningKey = true,
          IssuerSigningKey = key,
          ValidateIssuer = true,
          ValidIssuer = _configuration["Jwt:Issuer"],
          ValidateAudience = true,
          ValidAudience = _configuration["Jwt:Audience"],
          ValidateLifetime = true,
          ClockSkew = TimeSpan.FromMinutes(2)
        }, out SecurityToken validatedToken);
      
      return principal;
    }
    catch
    {
      throw new UnauthorizedException("Invalid token");
    }
  }
}
```

### 5. Shared JWT Authentication Registration

Add a shared registration helper so each protected service can wire up the same JWT validation flow.

```csharp
public static class AuthExtensions
{
  public static IServiceCollection AddJwtAuthentication(
    this IServiceCollection services, IConfiguration configuration)
  {
    var secret = configuration["Jwt:SecretKey"];
    var issuer = configuration["Jwt:Issuer"];
    var audience = configuration["Jwt:Audience"];

    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(secret));

    services.AddAuthentication(options =>
    {
      options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
      options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
    })
    .AddJwtBearer(options =>
    {
      options.TokenValidationParameters = new TokenValidationParameters
      {
        ValidateIssuerSigningKey = true,
        IssuerSigningKey = key,
        ValidateIssuer = true,
        ValidIssuer = issuer,
        ValidateAudience = true,
        ValidAudience = audience,
        ValidateLifetime = true,
        ClockSkew = TimeSpan.FromMinutes(2)
      };
    });

    services.AddScoped<ITokenService, JwtTokenService>();

    return services;
  }
}
```

### 6. MongoDB Base Repository (Folder: `Data`)

```csharp
public interface IBaseRepository<T> where T : class
{
  Task<T> GetByIdAsync(string id);
  Task<IEnumerable<T>> GetAllAsync();
  Task<T> CreateAsync(T entity);
  Task<T> UpdateAsync(string id, T entity);
  Task DeleteAsync(string id);
}

public class BaseRepository<T> : IBaseRepository<T> where T : class
{
  protected readonly IMongoCollection<T> _collection;
  
  public BaseRepository(IMongoDatabase database, string collectionName)
  {
    _collection = database.GetCollection<T>(collectionName);
  }
  
  public async Task<T> GetByIdAsync(string id)
  {
    var objectId = ObjectId.Parse(id);
    return await _collection.Find(Builders<T>.Filter.Eq("_id", objectId))
      .FirstOrDefaultAsync();
  }
  
  public async Task<IEnumerable<T>> GetAllAsync()
  {
    return await _collection.Find(_ => true).ToListAsync();
  }
  
  public async Task<T> CreateAsync(T entity)
  {
    await _collection.InsertOneAsync(entity);
    return entity;
  }
  
  public async Task<T> UpdateAsync(string id, T entity)
  {
    var objectId = ObjectId.Parse(id);
    await _collection.ReplaceOneAsync(
      Builders<T>.Filter.Eq("_id", objectId), entity);
    return entity;
  }
  
  public async Task DeleteAsync(string id)
  {
    var objectId = ObjectId.Parse(id);
    await _collection.DeleteOneAsync(Builders<T>.Filter.Eq("_id", objectId));
  }
}
```

This shared library contains the common MongoDB infrastructure and generic CRUD repository base so protected services can reuse the same connection and data access patterns.

Service-specific repositories should extend `BaseRepository<T>` and add domain-specific queries or indexes in each microservice.

### 6. Event Contracts and Messaging Helpers (Folder: `Messaging`)

```csharp
public interface IEventMessage
{
  string EventType { get; }
  DateTime OccurredAt { get; }
}

public class ClaimApprovedEvent : IEventMessage
{
  public string EventType => "ClaimApproved";
  public DateTime OccurredAt { get; set; } = DateTime.UtcNow;
  public string ClaimId { get; set; }
  public string UserId { get; set; }
  public string TokenId { get; set; }
  public string Status { get; set; }
}

public class UserUpdatedEvent : IEventMessage
{
  public string EventType => "UserUpdated";
  public DateTime OccurredAt { get; set; } = DateTime.UtcNow;
  public string UserId { get; set; }
  public string Username { get; set; }
  public string Role { get; set; }
}
```

```csharp
public static class MessagingExtensions
{
  public static IServiceCollection AddServiceBusMessaging(
    this IServiceCollection services, IConfiguration configuration)
  {
    services.AddSingleton<ServiceBusClient>(provider =>
      new ServiceBusClient(configuration["ServiceBus:ConnectionString"]));

    return services;
  }
}
```

This shared messaging layer should include event contract DTOs, standard topic/queue names, and common helper registration for Azure Service Bus clients. Actual event handlers and domain routing logic remain in each service.

### 7. MongoDB Configuration (Folder: `Configuration`)

```csharp
public interface IMongoConnection
{
  IMongoDatabase GetDatabase(string databaseName);
}

public class MongoConnection : IMongoConnection
{
  private readonly IMongoClient _client;
  
  public MongoConnection(string connectionString)
  {
    _client = new MongoClient(connectionString);
  }
  
  public IMongoDatabase GetDatabase(string databaseName)
  {
    return _client.GetDatabase(databaseName);
  }
}

public static class MongoConfiguration
{
  public static IServiceCollection AddMongoDb(
    this IServiceCollection services, string connectionString, string databaseName)
  {
    services.AddSingleton<IMongoConnection>(
      new MongoConnection(connectionString));
    services.AddScoped(provider =>
    {
      var connection = provider.GetRequiredService<IMongoConnection>();
      return connection.GetDatabase(databaseName);
    });
    
    return services;
  }
}
```

### 7. Logging (Folder: `Logging`)

```csharp
public interface IAppLogger
{
  void LogInfo(string message);
  void LogWarning(string message);
  void LogError(string message, Exception ex = null);
  void LogDebug(string message);
}

public class AppLogger : IAppLogger
{
  private readonly ILogger<AppLogger> _logger;
  
  public AppLogger(ILogger<AppLogger> logger)
  {
    _logger = logger;
  }
  
  public void LogInfo(string message) => _logger.LogInformation(message);
  public void LogWarning(string message) => _logger.LogWarning(message);
  public void LogError(string message, Exception ex = null) => 
    _logger.LogError(ex, message);
  public void LogDebug(string message) => _logger.LogDebug(message);
}
```

### 8. Extension Methods (Folder: `Extensions`)

```csharp
public static class ServiceExtensions
{
  public static IServiceCollection AddSharedServices(
    this IServiceCollection services, IConfiguration configuration)
  {
    services.AddScoped<ITokenService, JwtTokenService>();
    services.AddScoped<IAppLogger, AppLogger>();
    
    return services;
  }
}

public static class AuthExtensions
{
  public static IServiceCollection AddJwtAuthentication(
    this IServiceCollection services, IConfiguration configuration)
  {
    var secret = configuration["Jwt:SecretKey"];
    var issuer = configuration["Jwt:Issuer"];
    var audience = configuration["Jwt:Audience"];

    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(secret));

    services.AddAuthentication(options =>
    {
      options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
      options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
    })
    .AddJwtBearer(options =>
    {
      options.TokenValidationParameters = new TokenValidationParameters
      {
        ValidateIssuerSigningKey = true,
        IssuerSigningKey = key,
        ValidateIssuer = true,
        ValidIssuer = issuer,
        ValidateAudience = true,
        ValidAudience = audience,
        ValidateLifetime = true,
        ClockSkew = TimeSpan.FromMinutes(2)
      };
    });

    services.AddScoped<ITokenService, JwtTokenService>();
    return services;
  }
}

public static class StringExtensions
{
  public static bool IsValidEmail(this string email)
  {
    try
    {
      var addr = new System.Net.Mail.MailAddress(email);
      return addr.Address == email;
    }
    catch
    {
      return false;
    }
  }
}
```

## File Structure

```
MemeTokenHub.Shared/
├── Dtos/
│   ├── UserDto.cs
│   ├── TokenDto.cs
│   ├── ClaimDto.cs
│   ├── SocialDto.cs
│   └── PaymentDto.cs
├── Exceptions/
│   ├── MemeTokenHubException.cs
│   ├── NotFoundException.cs
│   ├── UnauthorizedException.cs
│   └── ValidationException.cs
├── Constants/
│   ├── UserRoles.cs
│   ├── ClaimStatus.cs
│   └── PaymentStatus.cs
├── Auth/
│   ├── ITokenService.cs
│   └── JwtTokenService.cs
├── Data/
│   ├── IBaseRepository.cs
│   └── BaseRepository.cs
├── Configuration/
│   ├── IMongoConnection.cs
│   ├── MongoConnection.cs
│   └── MongoConfiguration.cs
├── Logging/
│   ├── IAppLogger.cs
│   └── AppLogger.cs
├── Extensions/
│   ├── ServiceExtensions.cs
│   └── StringExtensions.cs
└── MemeTokenHub.Shared.csproj
```

## Usage in Services

Each service references the shared library and uses its components:

```csharp
// Startup in a protected service (Startup.cs or Program.cs)
services.AddSharedServices(configuration);
services.AddJwtAuthentication(configuration);
// Supply the owning service's database name, for example MemeTokenHubTokens.
// Never reuse one logical database across bounded contexts.
services.AddMongoDb(connectionString, serviceOwnedDatabaseName);

app.UseAuthentication();
app.UseAuthorization();

// In controller
[ApiController]
[Route("api/[controller]")]
public class UserController : ControllerBase
{
  private readonly IUserRepository _repository;
  private readonly IAppLogger _logger;
  
  public UserController(IUserRepository repository, IAppLogger logger)
  {
    _repository = repository;
    _logger = logger;
  }
}
```

## Benefits

- **DRY Principle**: No code duplication across services.
- **Consistency**: All services use the same DTOs and exceptions.
- **Maintainability**: Centralized configuration and utilities.
- **Testing**: Shared utilities can be tested once.
- **Scalability**: Easy to add new shared components.

This spec enables an AI agent to generate the complete shared library.
## Mission-Aligned Shared Contracts

All services must use consistent vocabulary for the community product. Add shared enums for `AccountType` (`Fan`, `KOL`, `Developer`, `Moderator`), `FollowTargetType` (`User`, `Token`, `Network`), `VoteValue` (`Hot`, `NotHot`), `ContentAccess` (`Public`, `Subscribers`), and `PaymentPurpose`. During migration, accept legacy role strings at the authentication boundary but emit only the new values in new DTOs/JWTs.

Add versioned event contracts for `TokenPublishedEvent`, `FollowChangedEvent`, `KolSupportChangedEvent`, `TokenVoteChangedEvent`, `PostPublishedEvent`, `SocialChannelVerifiedEvent`, and `PaymentConfirmedEvent`. Every event must include `EventId`, `EventType`, `SchemaVersion`, `OccurredAt`, `CorrelationId`, and the minimum resource identifiers needed by consumers. Do not put post bodies, wallet proofs, email addresses, payout data, or private claim evidence on the service bus.

Consumers must be idempotent by `EventId`; producers must use an outbox or equivalent durable publish pattern. Aggregate counts in Token and User services are projections of authoritative Social data and may be eventually consistent. Shared public DTOs must distinguish public profile/project data from private account, proof, moderation, and payment data.

## Shared Library Build Blueprint

The shared library is a small infrastructure/contract package, not a shared business-logic or database package. It implements the common requirements in `microservice-integration-instructions.md` without coupling domain deployments.

### Package Boundaries

Publish independently versioned packages for: API problem details/pagination, JWT and capability policies, event envelopes/contracts, outbox/consumer primitives, correlation/telemetry, MongoDB infrastructure, and test contract fixtures. Services import only required packages. Domain persistence models, repositories, provider clients, and business rules stay in their owning service.

Event changes are additive within a schema version. Breaking changes create a new schema version and consumers support the prior version during rolling deployment. Never remove an enum value until all stored data, JWTs, producers, and consumers are migrated. The library must not force all services to deploy simultaneously.

### Definition of Done

- Unit tests cover JWT validation, capability policies, problem details, envelope serialization, deduplication, outbox claiming, correlation propagation, and sensitive-field redaction.
- Contract fixtures exist for every event and are verified in producer and consumer builds.
- Packages use semantic versioning, generate API documentation, and publish a compatibility matrix.
- Sample service registration includes authentication before authorization, health endpoints, telemetry, MongoDB, outbox worker, Service Bus consumer, and graceful shutdown.
- The shared library is complete when two services can upgrade one minor version apart and exchange all supported event schemas without a coordinated release.
