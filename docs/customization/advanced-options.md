---
sidebar_position: 3
title: Advanced Options
---

# Advanced Options

## Exception Handling

By default, the generated mediator logs an exception thrown by a handler (with `apigeneratr_log_mediator`) and passes it
on. The endpoint then fails and the client receives an error status code.

If your responses can carry errors, for example a `Result` type, enable central exception handling:

```ini title=".globalconfig"
apigeneratr_mediator_exception_handler = true
```

The generator then creates `IRequestExceptionHandler` in the definitions project and calls it for every exception, except
for cancellations requested by the client:

```csharp title="RequestExceptionHandler.cs"
public class RequestExceptionHandler(ILogger<RequestExceptionHandler> logger) : IRequestExceptionHandler
{
    public TResponse Handle<TResponse>(Exception exception, object request)
    {
        logger.LogError(exception, "Handling {Request} failed", request.GetType().Name);

        if (typeof(TResponse) == typeof(CommandResponse))
            return (TResponse)(object)new CommandResponse(false, "Something went wrong.");

        // This response type cannot represent an error: let the exception pass on.
        ExceptionDispatchInfo.Capture(exception).Throw();
        return default!;
    }
}
```

```csharp title="Program.cs"
builder.Services.AddScoped<IRequestExceptionHandler, RequestExceptionHandler>();
```

Handlers can then stay free of `try`/`catch`, and the mapping from exceptions to error responses lives in one place.

## Logging

| Option                       | Logs                                                                           | Category                      |
|:-----------------------------|:-------------------------------------------------------------------------------|:------------------------------|
| `apigeneratr_log_mediator`   | Every handled request (`Debug`) and every handler exception (`Error`)          | `SourceMediator`              |
| `apigeneratr_log_websocket`  | Connections, disconnections and every sent event (`Debug`)                     | `SocketConnectionService`     |
| `apigeneratr_log_clientapi`  | Outgoing requests and incoming events on the client (`Debug`)                  | `Generated{Request}Sender`, `WebSocketService` |

Requests are logged with `ToString()`. Override it in requests that contain secrets.

## Missing Tokens

```ini title=".globalconfig"
apigeneratr_throws_on_missing_token = true
```

With this option, request senders throw an `InvalidOperationException` when a request that needs authorization is sent
before a token was set. Without it, the request is sent with an empty bearer token and the server answers `401`.
Requests with `AllowAnonymous` never need a token.

## Multi-Tenancy

ApiGeneratR supports applications in which users belong to a tenant. The tenant id travels in the token as the claim
`tenant_id` (`ClaimStatics.TenantId`).

**Requests:** before each request is handled, the generated endpoint passes the caller's tenant id to your
`ITenantInjector`. A typical implementation is the unit of work or `DbContext` of the request scope, which then filters
all queries by tenant:

```csharp
public interface IUnitOfWork : ITenantInjector
{
    // ...
}

services.AddScoped<ITenantInjector>(sp => sp.GetRequiredService<UnitOfWork>());
```

**Events:** add a channel named exactly `TenantChannel`:

```ini title=".globalconfig"
apigeneratr_auth_profiles = Tenant,Admin
apigeneratr_com_channels = TenantChannel:Tenant,AdminChannel:Admin
```

Connections to it require a `tenant_id` claim and are grouped by tenant. Events with the target `"Tenant"` get a
required `TenantId` and reach every connected member of that tenant:

```csharp
[Event("appointment-booked", "Tenant")]
public partial record AppointmentBookedEvent(Guid AppointmentId);

await new AppointmentBookedEvent(appointment.Id) { TenantId = appointment.TenantId }.Send(eventSender);
```

## Service Lifetimes

`AddGeneratedHandlerServices()` and `AddGeneratedClientApiServices()` accept a `ServiceLifetime` (default `Scoped`). See
[Dependency Injection](../setup/dependency-injection.md#3-service-lifetimes).
