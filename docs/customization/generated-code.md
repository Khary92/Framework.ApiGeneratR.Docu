---
sidebar_position: 2
title: Generated Code
---

# Generated Code Reference

Everything ApiGeneratR produces is plain C# behind interfaces. You can read it in your IDE (for Rider and Visual Studio
under *Dependencies → Analyzers → ApiGeneratR*), and you can replace any part by registering your own implementation.

Generated types live in the namespace `<Project>.Generated` of the project they are generated into.

## Attributes (every project)

| Type                         | Namespace              | Purpose                                                       |
|:-----------------------------|:-----------------------|:--------------------------------------------------------------|
| `RequestAttribute`           | `ApiGeneratR.Attributes` | Marks a request: route, auth profile, `RequestType`          |
| `RequestType`                | `ApiGeneratR.Attributes` | `Query` or `Command`                                          |
| `RequestHandlerAttribute`    | `ApiGeneratR.Attributes` | Marks the handler of a request type                           |
| `EventAttribute`             | `ApiGeneratR.Attributes` | Marks an event: event type and target                         |
| `ApiConsumerAttribute`       | `ApiGeneratR.Attributes` | Completes a client class and subscribes its event handlers    |
| `RequestResponseTag<T>`      | `ApiGeneratR.Tags`       | Declares the response type of a request                       |
| `ClaimStatics.TenantId`      | `ApiGeneratR.Statics`    | Name of the tenant claim (`tenant_id`)                        |

All of them are `internal`, so each project gets its own copy.

## Definitions Project

### Server side

| Type                                  | Purpose                                                                                 |
|:--------------------------------------|:----------------------------------------------------------------------------------------|
| `I{Request}Handler`                   | One interface per request, implemented by your handler                                  |
| `IMediator`                           | Combines all handler interfaces                                                         |
| `ApiExtensions.MapGeneratedApiEndpoints()` | One `POST` endpoint per request, plus `GetIdentityId()` / `GetTenantId()` for `ClaimsPrincipal` |
| `ITenantInjector`                     | Receives the tenant id before a request is handled (you implement it)                   |
| `IRequestExceptionHandler`            | Only with `apigeneratr_mediator_exception_handler` (you implement it)                   |
| `IEventSender` / `SocketConnectionService` | Manages WebSocket connections and sends events to users, tenants and channels      |
| `IIdentityIdMapper`                   | Maps identity ids to user ids for WebSocket connections (you implement it)              |
| `SocketServiceExtensions`             | `AddGeneratedSocketConnectionService()` and `MapGeneratedWebSocketEndpoint()`           |
| `EventEnvelope`                       | The wire format of an event: `Type`, `Payload` (JSON) and `Timestamp`                   |
| `IWebsocketEvent`                     | Implemented by every event, provides `Send(IEventSender)`                               |

### Client side

| Type                                     | Purpose                                                                     |
|:-----------------------------------------|:----------------------------------------------------------------------------|
| `IApiContainer` / `ConsumerApi`          | Facade over all client services, `SetToken(string)`                         |
| `ICommandSender` / `IQuerySender`        | `SendAsync` overloads for all commands and queries                          |
| `I{Request}Sender`                       | One sender per request, used by the facades                                 |
| `IApiClient` / `ApiHttpClient`           | Wraps the `HttpClient` all senders use                                      |
| `IEventReceiver` / `WebSocketService`    | WebSocket connection with automatic reconnect                               |
| `WebSocketReconnectEvent`                | Published locally after a reconnect                                         |
| `IEventPublisher` / `IEventSubscriber` / `EventService` | Local event bus                                              |
| `ApiFacadeExtensions`                    | `AddGeneratedClientApiServices()`                                           |
| `GeneratedDocumentation`                 | Markdown documentation of all requests and events, see below                |

## Handler Project

| Type                     | Purpose                                                                                   |
|:-------------------------|:------------------------------------------------------------------------------------------|
| `SourceMediator`         | Implements `IMediator`, calls the handlers, logs and handles exceptions                   |
| `MediatorExtensions`     | `AddGeneratedHandlerServices()` registers the mediator and all handlers                   |

## Client Projects

Every `[ApiConsumer]` class gets a generated partial part with the constructor, the API fields, the event
subscriptions and `Dispose()`. See [Client Services](../quickstart-guide/create-client-service.md).

## Generated Documentation

`GeneratedDocumentation` contains a Markdown description of every request and event of your API. Write it to a file,
for example at startup:

```csharp title="Program.cs"
GeneratedDocumentation.PrintDocumentationToPath("./Generated/Documentation.md");
```

Because it is generated from the same contract as the code, it is always up to date.

## Replacing Generated Parts

All generated services are registered against interfaces. To change a part, register your own implementation after
the generated one, for example a custom `IApiClient` that adds headers, or an `IEventSender` that forwards events to a
message broker. The rest of the generated code keeps working with your implementation.
