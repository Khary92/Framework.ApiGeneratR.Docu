---
sidebar_position: 5
title: Client Services
---

# Client Services

The generated client API is available through `IApiContainer`. For services that send requests or handle events, the
`[ApiConsumer]` attribute removes most of the wiring.

## 1. Sending Requests

`IApiContainer` bundles everything a client needs:

```csharp
@inject IApiContainer Api

var users = await Api.Queries.SendAsync(new GetAllUsersQuery());
var result = await Api.Commands.SendAsync(new CreateUserCommand(login, password, firstName, lastName));
```

`SendAsync` is overloaded for every request, so the return type is always the response type of that request.

Requests that need authorization send the token set with `SetToken(token)` as a bearer token. Without a token the
request is sent anyway and the server answers `401`, unless `apigeneratr_throws_on_missing_token` makes the client
throw an `InvalidOperationException` first. Non-success status codes throw an `HttpRequestException`.

## 2. The `ApiConsumer` Attribute

Decorate a `partial` class with `[ApiConsumer]` and list the events it handles:

```csharp title="UserService.cs"
using Api.Definitions.Events.User;
using Api.Definitions.Requests.Queries;
using ApiGeneratR.Attributes;

namespace Presentation.Web.State.User;

[ApiConsumer(typeof(UserCreatedEvent), typeof(UserDeletedEvent))]
public partial class UserService : IUserService
{
    public async Task InitializeAsync()
    {
        var users = await Queries.SendAsync(new GetAllUsersQuery());
        // ...
    }

    private Task HandleUserCreatedEventAsync(UserCreatedEvent @event)
    {
        // ...
        return Task.CompletedTask;
    }

    private Task HandleUserDeletedEventAsync(UserDeletedEvent @event)
    {
        // ...
        return Task.CompletedTask;
    }
}
```

For each listed event, the class needs a method `Task Handle{EventName}Async({EventName} @event)`. A missing handler is
a compile error, so no event can be forgotten.

`[ApiConsumer]` without arguments is valid as well, for services that only send requests or manage the connection.

## 3. What Gets Generated

The generated part of the class:

- has a constructor that takes `IApiContainer`
- exposes `Commands`, `Queries`, `EventReceiver`, `EventPublisher` and `EventSubscriber` as fields
- provides a private `SetToken(string token)` that sets the token for requests and the WebSocket connection
- subscribes all handlers in the constructor
- implements `IDisposable` and unsubscribes them in `Dispose()`

Classes are only completed in projects listed in `apigeneratr_project_clients`.

### Additional dependencies

The generated constructor only takes `IApiContainer`. If the service needs more, add your own constructor and chain it:

```csharp
[ApiConsumer(typeof(MessageReceivedEvent))]
public partial class MessageService : IMessageService
{
    private readonly ILoginService _loginService;

    public MessageService(IApiContainer apiContainer, ILoginService loginService) : this(apiContainer)
    {
        _loginService = loginService;
    }
}
```

To run code at the end of the generated constructor, implement the partial method `OnPartialConstructorCalled()`.

## 4. Available Interfaces

| Interface          | Description                                                                                                                   |
|:-------------------|:------------------------------------------------------------------------------------------------------------------------------|
| `IApiContainer`    | Facade over everything below. `SetToken(string)` sets the token for all senders and the event receiver.                       |
| `ICommandSender`   | `SendAsync(...)` overloads for all commands.                                                                                  |
| `IQuerySender`     | `SendAsync(...)` overloads for all queries.                                                                                   |
| `IEventReceiver`   | `ConnectAsync(Uri, CancellationToken)` and `DisposeAsync()` for the WebSocket connection, see [Event Channels](../setup/channels.md). |
| `IEventPublisher`  | `PublishAsync<TEvent>(TEvent)` on the local event bus.                                                                        |
| `IEventSubscriber` | `Subscribe<TEvent>(Func<TEvent, Task>)` and `Unsubscribe<TEvent>(...)` on the local event bus.                                |

:::info Local events
The event bus is not limited to server events. Publish your own client-side events with `IEventPublisher` and subscribe
to them with `IEventSubscriber` or `[ApiConsumer]`, for example to notify the UI about a login.
:::
