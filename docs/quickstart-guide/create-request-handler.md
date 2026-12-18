---
sidebar_position: 3
title: Implementing Request Handlers
---

# Implementing Request Handlers

Once a request is defined, the server needs a handler for it. Handlers contain your application logic and connect the
generated API to your code.

## 1. The `RequestHandler` Attribute

Decorate the handler with `[RequestHandler(typeof(TRequest))]` and implement the generated `I{Request}Handler`
interface:

```csharp title="CreateUserCommandHandler.cs"
using Api.Definitions.Dto;
using Api.Definitions.Generated;
using Api.Definitions.Requests.Commands;
using ApiGeneratR.Attributes;

namespace Core.Application.Handlers;

[RequestHandler(typeof(CreateUserCommand))]
public class CreateUserCommandHandler(IEventSender eventSender, UserMapper mapper, IUnitOfWork db)
    : ICreateUserCommandHandler
{
    public async Task<CommandResponse> HandleAsync(CreateUserCommand command, CancellationToken ct = default)
    {
        var user = mapper.ToDomainEntity(command);
        db.Users.Add(user);

        // Events are sent through the generated Send method
        await mapper.ToCreatedEvent(user).Send(eventSender);

        return new CommandResponse(true, "User created successfully");
    }
}
```

The handler must live in the project configured as `apigeneratr_project_handler`.

## 2. How Requests Reach the Handler

```text
Client: Api.Commands.SendAsync(command)
  → POST /create-user                 (generated endpoint, authorization, IdentityId)
  → IMediator.HandleAsync(command)    (generated SourceMediator, logging, exception handling)
  → ICreateUserCommandHandler         (your code)
```

`AddGeneratedHandlerServices()` registers the mediator and every handler, so constructor injection works as usual.

## 3. Sending Events

The generated `IEventSender` is injected like any other service. Each event gets a generated `Send(IEventSender)`
method that knows its target, so the handler does not need to know who receives it:

```csharp
await new UserDeletedEvent(user.Id).Send(eventSender);
```

See [Defining Events](./create-events.md) for targets.

## 4. Errors

By default, an exception thrown by a handler is logged by the mediator (with `apigeneratr_log_mediator`) and passed on,
so the client receives an error status code.

If your responses can represent errors, enable `apigeneratr_mediator_exception_handler` and let an
`IRequestExceptionHandler` turn exceptions into responses centrally, instead of wrapping every handler in
`try`/`catch`. See [Advanced Options](../customization/advanced-options.md#exception-handling).

## 5. Design Guidance

A good handler:

- handles exactly one request type
- coordinates one use case and delegates domain logic to dedicated services
- sends the events that describe what changed
- returns the response type declared by `RequestResponseTag<T>`

:::tip
Think of a request handler as the server-side entry point of one use case.
:::
