---
sidebar_position: 2
title: Defining Requests
---

# Defining API Requests

Requests are the payloads sent from the client to the server. They are the shared contract, and they give the generator
everything it needs to create the endpoint, the handler interface and the typed client method.

:::warning Compilation Required
The definitions project needs at least one request **and** one event. Without them, the client API is not generated.
:::

## 1. The `Request` Attribute

Every request is decorated with `[Request(route, authProfile, requestType)]` and implements `RequestResponseTag<TResponse>`.

| Parameter     | Description                                                                                                                                       |
|:--------------|:--------------------------------------------------------------------------------------------------------------------------------------------------|
| `route`       | The route of the generated `POST` endpoint, for example `"login"` becomes `POST /login`. It must be unique.                                       |
| `authProfile` | One of the configured [auth profiles](../setup/auth-profiles.md) or `"AllowAnonymous"`. Checked at compile time by the `AUTHANALYZE001` analyzer. |
| `requestType` | `RequestType.Command` for write operations, `RequestType.Query` for read operations. It decides whether the request appears on `Commands` or `Queries` of the client API. |

`RequestResponseTag<TResponse>` is a generated marker interface that declares the response type.

## 2. Defining a Query

```csharp title="LoginQuery.cs"
using ApiGeneratR.Attributes;
using ApiGeneratR.Tags;

namespace Api.Definitions.Requests.Queries;

[Request("login", "AllowAnonymous", RequestType.Query)]
public record LoginQuery(string Email, string Password) : RequestResponseTag<LoginResponse>
{
    // Keep secrets out of logs
    public override string ToString() => $"LoginQuery (Email: {Email}, Password: [redacted])";
}
```

## 3. Defining a Command

```csharp title="CreateUserCommand.cs"
using Api.Definitions.Dto;
using ApiGeneratR.Attributes;
using ApiGeneratR.Tags;

namespace Api.Definitions.Requests.Commands;

[Request("create-user", "User", RequestType.Command)]
public record CreateUserCommand(
    string LoginName,
    string InitialPassword,
    string FirstName,
    string LastName) : RequestResponseTag<CommandResponse>;
```

## 4. The Caller's Identity

A request that has a property named `IdentityId` is filled in by the server: the generated endpoint replaces it with
the identity id from the token (`ClaimTypes.NameIdentifier`) before the handler runs. The client cannot fake it.

```csharp title="ChangePasswordCommand.cs"
[Request("change-password", "User", RequestType.Command)]
public record ChangePasswordCommand(string OldPassword, string NewPassword, Guid IdentityId = default)
    : RequestResponseTag<CommandResponse>
{
    public override string ToString() =>
        $"ChangePasswordCommand (OldPassword: [redacted], NewPassword: [redacted], IdentityId: [redacted])";
}
```

On the client, simply leave it out: `new ChangePasswordCommand(oldPassword, newPassword)`.

:::info
The value is set with a `with` expression, so requests using `IdentityId` must be **records**, and the property must be
a `Guid`.
:::

## 5. What Gets Generated

For each request, the generator creates:

| Where       | What                                                                                                                       |
|:------------|:---------------------------------------------------------------------------------------------------------------------------|
| Definitions | `I{Request}Handler` with `Task<TResponse> HandleAsync(TRequest request, CancellationToken ct = default)`                    |
| Definitions | A `SendAsync` overload on `ICommandSender` or `IQuerySender`, and a dedicated `I{Request}Sender`                            |
| Definitions | A minimal API endpoint inside `MapGeneratedApiEndpoints()` that returns `200 OK` with the response, or `404` for `null`     |
| Handlers    | A `HandleAsync` overload on the `SourceMediator`, once a [handler](./create-request-handler.md) exists                      |

:::tip Security Best Practice
Requests are logged with `ToString()` when logging is enabled. Override it in requests that carry passwords, tokens or
personal data, as shown above.
:::
