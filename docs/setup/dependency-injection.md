---
sidebar_position: 5
title: Dependency Injection
---

# Dependency Injection Setup

ApiGeneratR generates extension methods that register everything it generated. A few small services are left to you,
because only your application knows how to provide them.

:::important
The extension methods exist only **after the generator has seen at least one request, one event and one handler**.
Build once after defining them and inspect the generated files if something is missing.
:::

## 1. Server

```csharp title="Program.cs"
// Generated: mediator, all I{Request}Handler implementations (Scoped by default)
builder.Services.AddGeneratedHandlerServices();

// Generated: IEventSender (WebSocket connections) and the server-side IEventPublisher
builder.Services.AddGeneratedSocketConnectionService();

// Required by the generated code, implemented by you
builder.Services.AddSingleton<IIdentityIdMapper, MyIdentityIdMapper>();
builder.Services.AddScoped<ITenantInjector, MyTenantInjector>();

// Only with apigeneratr_mediator_exception_handler = true
builder.Services.AddScoped<IRequestExceptionHandler, MyRequestExceptionHandler>();

// Authentication and one policy per auth profile
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer(/* ... */);
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("User", policy => policy.RequireRole("user"));
});

var app = builder.Build();

app.UseWebSockets();
app.UseAuthentication();
app.UseAuthorization();

app.MapGeneratedApiEndpoints();
app.MapGeneratedWebSocketEndpoint();
```

### Services you provide

| Interface                  | Required                                     | Purpose                                                                                                                                                                                       |
|:---------------------------|:---------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `IIdentityIdMapper`        | always                                       | Maps the identity id from the token (`ClaimTypes.NameIdentifier`) to your domain user id. WebSocket connections are stored under that user id, which is the id `Single` events are sent to. |
| `ITenantInjector`          | always                                       | Receives the tenant id of the caller (claim `tenant_id`) before each request is handled. Without multi-tenancy, register an implementation that does nothing.                                |
| `IRequestExceptionHandler` | `apigeneratr_mediator_exception_handler`     | Turns exceptions thrown by handlers into responses. See [Advanced Options](../customization/advanced-options.md#exception-handling).                                                       |

```csharp title="Single tenant applications"
public class SingleTenantInjector : ITenantInjector
{
    public void SetTenantId(Guid tenantId)
    {
    }
}
```

All of these interfaces are generated into the `<Definitions>.Generated` namespace.

## 2. Client

```csharp title="Program.cs"
// The HTTP client used by all generated request senders
services.AddHttpClient<IApiClient, ApiHttpClient>(client =>
{
    client.BaseAddress = new Uri(BaseUrl); // for example "http://core-server:8080/"
});

// IApiContainer, command and query senders, IEventReceiver and the local event bus (Scoped by default)
services.AddGeneratedClientApiServices();
```

The base address is intentionally not generated, as it depends on proxies and deployment.

## 3. Service Lifetimes

`AddGeneratedHandlerServices` and `AddGeneratedClientApiServices` take an optional `ServiceLifetime`, which defaults to
`Scoped`:

```csharp
builder.Services.AddGeneratedHandlerServices(ServiceLifetime.Transient);
services.AddGeneratedClientApiServices(ServiceLifetime.Singleton);
```

On the client, the lifetime decides who shares a token and a WebSocket connection. In Blazor Server, `Scoped` means
one API instance per user circuit, which is usually what you want. In a desktop app, `Singleton` is often the better
fit.

`AddGeneratedSocketConnectionService` always registers its services as singletons, because the server keeps one set of
WebSocket connections for the whole application.
