# .NET & ASP.NET Core: Complete Study Material & Technical Guide

### Concepts, Example Code, Real-Time Scenarios & Practice Problems with Solutions

---

## Table of Contents

1. [The .NET Ecosystem & Runtime Architecture](#1-the-net-ecosystem--runtime-architecture)
2. [Modern C# Essentials for Full-Stack Developers](#2-modern-c-essentials-for-full-stack-developers)
3. [Project Setup, Solution Structure & Configuration](#3-project-setup-solution-structure--configuration)
4. [Dependency Injection (DI) & Service Lifetimes](#4-dependency-injection-di--service-lifetimes)
5. [ASP.NET Core Request Pipeline & Middleware](#5-aspnet-core-request-pipeline--middleware)
6. [Routing, Controllers & Minimal APIs](#6-routing-controllers--minimal-apis)
7. [Model Binding, Validation & DTO Mapping](#7-model-binding-validation--dto-mapping)
8. [Entity Framework Core (EF Core), LINQ & Migrations](#8-entity-framework-core-ef-core-linq--migrations)
9. [ASP.NET Core MVC & Razor Views](#9-aspnet-core-mvc--razor-views)
10. [Blazor (Interactive Server & WebAssembly)](#10-blazor-interactive-server--webassembly)
11. [Authentication, Authorization, Identity & JWT](#11-authentication-authorization-identity--jwt)
12. [Global Exception Handling & ProblemDetails](#12-global-exception-handling--problemdetails)
13. [Caching, Rate Limiting & Performance Tuning](#13-caching-rate-limiting--performance-tuning)
14. [Background Services, Channels & Messaging](#14-background-services-channels--messaging)
15. [Real-Time Communication with SignalR](#15-real-time-communication-with-signalr)
16. [Security Best Practices (OWASP Top 10 in .NET)](#16-security-best-practices-owasp-top-10-in-net)
17. [Automated Testing (xUnit, Moq, WebApplicationFactory)](#17-automated-testing-xunit-moq-webapplicationfactory)
18. [Logging, Metrics & OpenTelemetry](#18-logging-metrics--opentelemetry)
19. [Docker, CI/CD & Production Deployment](#19-docker-cicd--production-deployment)
20. [End-to-End Capstone: OrderFlow Clean Architecture API](#20-end-to-end-capstone-orderflow-clean-architecture-api)
21. [Real-Time Enterprise Scenarios & Solutions](#21-real-time-enterprise-scenarios--solutions)
22. [Practice Problems with Complete Solutions](#22-practice-problems-with-complete-solutions)

---

## 1. The .NET Ecosystem & Runtime Architecture

Modern .NET (`.NET 8` LTS / `.NET 9`) is a cross-platform, open-source, high-performance framework for building web APIs, web apps, cloud microservices, desktop apps, and mobile apps.

### 1.1 High-Level Compilation & Execution Flow

```
C# Source Code (.cs)
       │
       ▼
Roslyn Compiler (csc)
       │
       ▼
Intermediate Language (IL / MSIL) + Metadata (.dll)
       │
       ▼
CLR (CoreCLR) + RyuJIT Compiler
       │
       ▼
Native Machine Code (x64 / ARM64)
       │
       ▼
Execution with Garbage Collector (GC), ThreadPool, Async State Machines
```

### 1.2 Choosing the Right .NET Web Model

| Use Case | Recommended Technology | Why |
| :--- | :--- | :--- |
| High-throughput REST APIs / Microservices | **ASP.NET Core Minimal APIs** or **Controllers** | Low memory footprint, native OpenAPI, AOT-friendly |
| Server-rendered enterprise portals | **ASP.NET Core MVC** or **Razor Pages** | Built-in model binding, anti-forgery, tag helpers |
| Interactive C# full-stack web apps | **Blazor Web App** (SSR + Server/WASM) | Share C# DTOs & validation between client and server |
| Real-time dashboards / Chat / Notifications | **SignalR** | Automatic fallback: WebSockets → SSE → Long Polling |
| Scheduled jobs / Queue consumers | **BackgroundService / IHostedService** | Lightweight in-process worker inside ASP.NET Core |

---

## 2. Modern C# Essentials for Full-Stack Developers

### 2.1 Records, Primary Constructors & Pattern Matching

```csharp
namespace OrderFlow.Domain;

// Immutable DTO using positional record
public sealed record CreateOrderRequest(
    Guid CustomerId,
    IReadOnlyList<OrderItemDto> Items,
    string? CouponCode = null);

public sealed record OrderItemDto(int ProductId, int Quantity, decimal UnitPrice);

// Pattern matching for shipping calculation
public static class ShippingCalculator
{
    public static decimal Calculate(decimal orderTotal, bool isPrime, string country) =>
        (orderTotal, isPrime, country) switch
        {
            (_, true, _) => 0m,
            (>= 100m, false, "IN" or "US") => 0m,
            (< 100m, false, "IN") => 99m,
            _ => 25m
        };
}
```

### 2.2 Asynchronous Programming (`async` / `await` & `CancellationToken`)

Always propagate `CancellationToken` from controller actions down to EF Core and `HttpClient` calls so aborted client requests stop wasting database and CPU resources.

```csharp
public async Task<OrderSummaryDto> GetOrderSummaryAsync(
    Guid orderId,
    CancellationToken ct = default)
{
    var orderTask = _orderRepo.GetByIdAsync(orderId, ct);
    var discountTask = _pricingClient.GetActiveDiscountsAsync(ct);

    await Task.WhenAll(orderTask, discountTask);

    var order = await orderTask;
    var discounts = await discountTask;

    return new OrderSummaryDto(order.Id, order.Total, discounts.Count);
}
```

---

## 3. Project Setup, Solution Structure & Configuration

### 3.1 CLI Commands (Clean Architecture Layout)

```bash
dotnet new sln -n OrderFlow
dotnet new classlib -n OrderFlow.Domain
dotnet new classlib -n OrderFlow.Application
dotnet new classlib -n OrderFlow.Infrastructure
dotnet new webapi -n OrderFlow.Api
dotnet new xunit -n OrderFlow.Tests

dotnet sln add OrderFlow.Domain OrderFlow.Application OrderFlow.Infrastructure OrderFlow.Api OrderFlow.Tests

dotnet add OrderFlow.Application reference OrderFlow.Domain
dotnet add OrderFlow.Infrastructure reference OrderFlow.Application
dotnet add OrderFlow.Api reference OrderFlow.Application OrderFlow.Infrastructure
dotnet add OrderFlow.Tests reference OrderFlow.Api
```

### 3.2 Strongly Typed Configuration (`IOptions<T>`)

```csharp
// appsettings.json
{
  "Jwt": {
    "Issuer": "https://api.orderflow.local",
    "Audience": "https://app.orderflow.local",
    "SecretKey": "REPLACE_WITH_ENV_VAR_MIN_32_CHARS",
    "AccessTokenMinutes": 30
  }
}
```

```csharp
// JwtOptions.cs
public sealed class JwtOptions
{
    public const string SectionName = "Jwt";
    public required string Issuer { get; init; }
    public required string Audience { get; init; }
    public required string SecretKey { get; init; }
    public int AccessTokenMinutes { get; init; } = 30;
}

// Program.cs
builder.Services
    .AddOptions<JwtOptions>()
    .Bind(builder.Configuration.GetSection(JwtOptions.SectionName))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

---

## 4. Dependency Injection (DI) & Service Lifetimes

ASP.NET Core includes a built-in IoC container. Understanding lifetimes prevents memory leaks and concurrency bugs.

| Lifetime | Created When | Typical Use Case | Danger |
| :--- | :--- | :--- | :--- |
| **Transient** | Every time requested | Lightweight stateless services, validators | Heavy objects waste allocations |
| **Scoped** | Once per HTTP request | `DbContext`, Repositories, Unit of Work | Never inject into a Singleton (Captive Dependency) |
| **Singleton** | Once for app lifetime | `IMemoryCache`, `HttpClient` factory, config | Must be thread-safe! |

```csharp
builder.Services.AddSingleton<IDateTimeProvider, SystemDateTimeProvider>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddTransient<IOrderValidator, OrderValidator>();
```

---

## 5. ASP.NET Core Request Pipeline & Middleware

Middleware components execute in registration order on the way in, and in **reverse order** on the way out.

```
Request ──► ExceptionHandler ──► HttpsRedirection ──► Routing ──► CORS ──► AuthN ──► AuthZ ──► Endpoint
Response ◄──────────────────────────────────────────────────────────────────────────────────────────
```

### 5.1 Custom Request Timing Middleware

```csharp
public sealed class RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
{
    public async Task InvokeAsync(HttpContext context)
    {
        var sw = System.Diagnostics.Stopwatch.StartNew();
        try
        {
            await next(context);
        }
        finally
        {
            sw.Stop();
            context.Response.Headers["X-Response-Time-Ms"] = sw.ElapsedMilliseconds.ToString();
            logger.LogInformation(
                "HTTP {Method} {Path} responded {StatusCode} in {ElapsedMs}ms",
                context.Request.Method,
                context.Request.Path,
                context.Response.StatusCode,
                sw.ElapsedMilliseconds);
        }
    }
}
```

---

## 6. Routing, Controllers & Minimal APIs

### 6.1 Minimal API Route Group

```csharp
var orders = app.MapGroup("/api/v1/orders")
    .WithTags("Orders")
    .RequireAuthorization();

orders.MapGet("/", async (IOrderService service, int page = 1, int pageSize = 20, CancellationToken ct = default) =>
{
    var result = await service.GetPagedAsync(page, pageSize, ct);
    return TypedResults.Ok(result);
});

orders.MapGet("/{id:guid}", async (Guid id, IOrderService service, CancellationToken ct) =>
{
    var order = await service.GetByIdAsync(id, ct);
    return order is not null ? TypedResults.Ok(order) : TypedResults.NotFound();
});

orders.MapPost("/", async (CreateOrderRequest req, IOrderService service, CancellationToken ct) =>
{
    var created = await service.CreateAsync(req, ct);
    return TypedResults.Created($"/api/v1/orders/{created.Id}", created);
});
```

### 6.2 API Controller

```csharp
[ApiController]
[Route("api/v1/[controller]")]
[Authorize]
public sealed class OrdersController(IOrderService orderService) : ControllerBase
{
    [HttpGet("{id:guid}")]
    [ProducesResponseType<OrderDto>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<OrderDto>> GetById(Guid id, CancellationToken ct)
    {
        var order = await orderService.GetByIdAsync(id, ct);
        return order is null ? NotFound() : Ok(order);
    }
}
```

---

## 7. Model Binding, Validation & DTO Mapping

Never expose EF Core entity classes directly in API responses (prevents over-posting and circular JSON references).

```csharp
using System.ComponentModel.DataAnnotations;

public sealed record RegisterUserRequest(
    [Required, EmailAddress, MaxLength(200)] string Email,
    [Required, MinLength(8), MaxLength(100)] string Password,
    [Required, MinLength(2), MaxLength(120)] string FullName);
```

---

## 8. Entity Framework Core (EF Core), LINQ & Migrations

### 8.1 Entities & `DbContext`

```csharp
public sealed class Order
{
    public Guid Id { get; set; } = Guid.NewGuid();
    public Guid CustomerId { get; set; }
    public OrderStatus Status { get; set; } = OrderStatus.Pending;
    public decimal TotalAmount { get; set; }
    public DateTime CreatedAtUtc { get; set; } = DateTime.UtcNow;
    public byte[] RowVersion { get; set; } = []; // Optimistic concurrency token

    public ICollection<OrderItem> Items { get; set; } = [];
}

public sealed class OrderItem
{
    public int Id { get; set; }
    public Guid OrderId { get; set; }
    public Order Order { get; set; } = null!;
    public int ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}

public enum OrderStatus { Pending = 0, Paid = 1, Shipped = 2, Cancelled = 3 }
```

```csharp
public sealed class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Order>(entity =>
        {
            entity.HasKey(o => o.Id);
            entity.Property(o => o.TotalAmount).HasPrecision(18, 2);
            entity.Property(o => o.RowVersion).IsRowVersion();
            entity.HasIndex(o => new { o.CustomerId, o.CreatedAtUtc });
            entity.HasMany(o => o.Items)
                  .WithOne(i => i.Order)
                  .HasForeignKey(i => i.OrderId)
                  .OnDelete(DeleteBehavior.Cascade);
        });
    }
}
```

### 8.2 High-Performance EF Core Queries

```csharp
// Read-only query: ALWAYS use AsNoTracking()
var recentOrders = await db.Orders
    .AsNoTracking()
    .Where(o => o.CustomerId == customerId && o.Status != OrderStatus.Cancelled)
    .OrderByDescending(o => o.CreatedAtUtc)
    .Select(o => new OrderSummaryDto(o.Id, o.TotalAmount, o.Status, o.Items.Count))
    .Take(20)
    .ToListAsync(ct);

// Bulk update without loading entities into memory (EF Core 7+)
await db.Orders
    .Where(o => o.Status == OrderStatus.Pending && o.CreatedAtUtc < DateTime.UtcNow.AddDays(-7))
    .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, OrderStatus.Cancelled), ct);
```

### 8.3 EF Core Migrations CLI

```bash
dotnet ef migrations add InitialCreate --project OrderFlow.Infrastructure --startup-project OrderFlow.Api
dotnet ef database update --project OrderFlow.Infrastructure --startup-project OrderFlow.Api
dotnet ef migrations script --idempotent -o migrate.sql --project OrderFlow.Infrastructure --startup-project OrderFlow.Api
```

---

## 9. ASP.NET Core MVC & Razor Views

```html
@model IReadOnlyList<OrderSummaryDto>
@{
    ViewData["Title"] = "My Orders";
}

<h2>@ViewData["Title"]</h2>
<table class="table table-striped">
    <thead>
        <tr>
            <th>Order ID</th>
            <th>Status</th>
            <th>Total</th>
            <th>Items</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var order in Model)
        {
            <tr>
                <td><a asp-controller="Orders" asp-action="Details" asp-route-id="@order.Id">@order.Id</a></td>
                <td>@order.Status</td>
                <td>@order.Total.ToString("C")</td>
                <td>@order.ItemCount</td>
            </tr>
        }
    </tbody>
</table>
```

---

## 10. Blazor (Interactive Server & WebAssembly)

```razor
@page "/orders"
@inject HttpClient Http
@rendermode InteractiveServer

<h3>Orders</h3>

@if (_orders is null)
{
    <p><em>Loading...</em></p>
}
else
{
    <ul>
        @foreach (var order in _orders)
        {
            <li>@order.Id — @order.Total.ToString("C") (@order.Status)</li>
        }
    </ul>
}

@code {
    private List<OrderSummaryDto>? _orders;

    protected override async Task OnInitializedAsync()
    {
        _orders = await Http.GetFromJsonAsync<List<OrderSummaryDto>>("api/v1/orders");
    }
}
```

---

## 11. Authentication, Authorization, Identity & JWT

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

var jwt = builder.Configuration.GetSection("Jwt").Get<JwtOptions>()!;

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = jwt.Issuer,
            ValidAudience = jwt.Audience,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwt.SecretKey)),
            ClockSkew = TimeSpan.FromSeconds(30)
        };
    });

builder.Services.AddAuthorizationBuilder()
    .AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"));
```

---

## 12. Global Exception Handling & ProblemDetails

```csharp
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

public sealed class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        logger.LogError(exception, "Unhandled exception occurred: {Message}", exception.Message);

        var problem = new ProblemDetails
        {
            Status = StatusCodes.Status500InternalServerError,
            Title = "An unexpected error occurred.",
            Type = "https://httpstatuses.com/500",
            Instance = httpContext.Request.Path
        };

        httpContext.Response.StatusCode = problem.Status.Value;
        await httpContext.Response.WriteAsJsonAsync(problem, cancellationToken);
        return true;
    }
}
```

Register in `Program.cs`:
```csharp
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();
app.UseExceptionHandler();
```

---

## 13. Caching, Rate Limiting & Performance Tuning

### 13.1 Built-in Rate Limiting (.NET 8+)

```csharp
using Microsoft.AspNetCore.RateLimiting;
using System.Threading.RateLimiting;

builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddFixedWindowLimiter("api", opt =>
    {
        opt.PermitLimit = 100;
        opt.Window = TimeSpan.FromMinutes(1);
        opt.QueueLimit = 0;
    });
});

app.UseRateLimiter();
```

### 13.2 Distributed Redis Caching

```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "OrderFlow_";
});
```

---

## 14. Background Services, Channels & Messaging

```csharp
using System.Threading.Channels;

public sealed class OrderNotificationWorker(
    ChannelReader<Guid> channel,
    IServiceScopeFactory scopeFactory,
    ILogger<OrderNotificationWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var orderId in channel.ReadAllAsync(stoppingToken))
        {
            try
            {
                using var scope = scopeFactory.CreateScope();
                var emailService = scope.ServiceProvider.GetRequiredService<IEmailService>();
                await emailService.SendOrderConfirmationAsync(orderId, stoppingToken);
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Failed to process notification for order {OrderId}", orderId);
            }
        }
    }
}
```

---

## 15. Real-Time Communication with SignalR

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.SignalR;

[Authorize]
public sealed class OrderHub : Hub
{
    public async Task SubscribeToOrder(string orderId)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, $"order-{orderId}");
    }
}
```

Broadcasting from a service:
```csharp
await hubContext.Clients.Group($"order-{order.Id}")
    .SendAsync("OrderStatusChanged", new { order.Id, order.Status }, ct);
```

---

## 16. Security Best Practices (OWASP Top 10 in .NET)

- **SQL Injection**: Use EF Core LINQ or parameterized `FromSqlInterpolated(...)`. Never concatenate strings into `FromSqlRaw(...)`.
- **XSS**: Razor automatically HTML-encodes `@variable`. Avoid `@Html.Raw(...)` on untrusted data.
- **CSRF**: MVC/Razor Pages auto-validate anti-forgery tokens on `POST` forms.
- **CORS**: Never combine `AllowAnyOrigin()` with `AllowCredentials()`. Explicitly list trusted origins.
- **Secrets**: Use `dotnet user-secrets` locally and Azure Key Vault / Environment Variables in production.

---

## 17. Automated Testing (xUnit, Moq, WebApplicationFactory)

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using System.Net;
using Xunit;

public sealed class OrdersApiTests(WebApplicationFactory<Program> factory)
    : IClassFixture<WebApplicationFactory<Program>>
{
    [Fact]
    public async Task GetOrders_WithoutToken_ReturnsUnauthorized()
    {
        var client = factory.CreateClient();
        var response = await client.GetAsync("/api/v1/orders");
        Assert.Equal(HttpStatusCode.Unauthorized, response.StatusCode);
    }
}
```

---

## 18. Logging, Metrics & OpenTelemetry

Use structured logging message templates (never string interpolation inside `_logger.LogInformation($"...")`):

```csharp
_logger.LogInformation("Order {OrderId} created for Customer {CustomerId} with Total {Total}",
    order.Id, order.CustomerId, order.TotalAmount);
```

---

## 19. Docker, CI/CD & Production Deployment

### 19.1 Multi-Stage Dockerfile (.NET 8)

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore OrderFlow.Api/OrderFlow.Api.csproj
RUN dotnet publish OrderFlow.Api/OrderFlow.Api.csproj -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
USER app
COPY --from=build /app/publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "OrderFlow.Api.dll"]
```

---

## 20. End-to-End Capstone: OrderFlow Clean Architecture API

```csharp
public interface IOrderService
{
    Task<OrderDto?> GetByIdAsync(Guid id, CancellationToken ct);
    Task<OrderDto> CreateAsync(CreateOrderRequest request, CancellationToken ct);
}

public sealed class OrderService(AppDbContext db) : IOrderService
{
    public async Task<OrderDto?> GetByIdAsync(Guid id, CancellationToken ct) =>
        await db.Orders
            .AsNoTracking()
            .Where(o => o.Id == id)
            .Select(o => new OrderDto(o.Id, o.CustomerId, o.TotalAmount, o.Status, o.CreatedAtUtc))
            .FirstOrDefaultAsync(ct);

    public async Task<OrderDto> CreateAsync(CreateOrderRequest request, CancellationToken ct)
    {
        var order = new Order
        {
            CustomerId = request.CustomerId,
            TotalAmount = request.Items.Sum(i => i.UnitPrice * i.Quantity),
            Items = request.Items.Select(i => new OrderItem
            {
                ProductId = i.ProductId,
                Quantity = i.Quantity,
                UnitPrice = i.UnitPrice
            }).ToList()
        };

        db.Orders.Add(order);
        await db.SaveChangesAsync(ct);

        return new OrderDto(order.Id, order.CustomerId, order.TotalAmount, order.Status, order.CreatedAtUtc);
    }
}
```

---

## 21. Real-Time Enterprise Scenarios & Solutions

### Scenario 1: Concurrent Order Updates (Optimistic Concurrency)
When two admins edit the same `Order` simultaneously, EF Core throws `DbUpdateConcurrencyException` because `RowVersion` no longer matches. Catch it and return `409 Conflict`:

```csharp
try
{
    await db.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException)
{
    return Results.Conflict(new { message = "The record was modified by another user. Please refresh and retry." });
}
```

### Scenario 2: Resilient External HTTP Calls (`IHttpClientFactory`)
Never instantiate `new HttpClient()` inside a loop (causes socket exhaustion). Register typed clients with retry policies using `Microsoft.Extensions.Http.Resilience`.

```csharp
builder.Services.AddHttpClient<IPaymentGateway, PaymentGateway>(client =>
{
    client.BaseAddress = new Uri("https://payments.example.com/");
    client.Timeout = TimeSpan.FromSeconds(10);
}).AddStandardResilienceHandler();
```

---

## 22. Practice Problems with Complete Solutions

### Problem 1: Fix Captive Dependency Bug
**Task**: A developer injects `AppDbContext` (Scoped) into `CacheWarmupService` (Singleton), causing a runtime exception. How do you fix it?

**Solution**: Inject `IServiceScopeFactory` into the Singleton and create a scope per operation:
```csharp
using var scope = _scopeFactory.CreateScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
```

### Problem 2: Implement Cursor-Based Pagination in EF Core
**Solution**:
```csharp
var page = await db.Orders
    .AsNoTracking()
    .Where(o => lastCreatedAt == null || o.CreatedAtUtc < lastCreatedAt)
    .OrderByDescending(o => o.CreatedAtUtc)
    .Take(20)
    .ToListAsync(ct);
```

### Problem 3: Custom Authorization Requirement (Resource Owner)
**Solution**: Check `order.CustomerId == userId` in the service or implement an `IAuthorizationHandler` with `OperationAuthorizationRequirement`.