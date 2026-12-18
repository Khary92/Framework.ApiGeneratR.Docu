---
sidebar_position: 6
title: Event Channels
---

# Connecting to Event Channels

Events travel from the server to the clients over WebSockets. Channels group those connections, so that each client
only connects to (and receives) what it is allowed to.

## 1. Define Channels

Channels are configured in `.globalconfig` as `Name:AuthProfile` pairs:

```ini title=".globalconfig"
apigeneratr_com_channels = UserChannel:User,AdminChannel:Admin
```

Each channel becomes a WebSocket endpoint protected by its auth profile. The profile must be listed in
`apigeneratr_auth_profiles` or be `AllowAnonymous`.

:::important Naming convention
Events that target an auth profile are sent to the channel named **`<Profile>Channel`**. An event with the target
`User` is broadcast to `UserChannel`, an event with the target `Admin` to `AdminChannel`. Name your channels
accordingly, see [Defining Events](../quickstart-guide/create-events.md#2-event-targets).
:::

## 2. Endpoint Naming

The endpoint is `/ws/events/` followed by the channel name in lowercase:

- `UserChannel` → `/ws/events/userchannel`
- `AdminChannel` → `/ws/events/adminchannel`

## 3. Connect to a Channel

Set the token first, then connect through the generated `IEventReceiver`:

```csharp title="LoginService.cs"
[ApiConsumer]
public partial class LoginService
{
    public async Task Login(string token)
    {
        SetToken(token);
        await EventReceiver.ConnectAsync(new Uri("ws://core-server:8080/ws/events/userchannel"), CancellationToken.None);
    }

    public async Task Logout()
    {
        SetToken(string.Empty);
        await EventReceiver.DisposeAsync();
    }
}
```

`ConnectAsync` throws an `InvalidOperationException` when no token is set and returns once the first connection is
established. Received events are published on the client-side event bus, where [`[ApiConsumer]`](../quickstart-guide/create-client-service.md)
classes and `IEventSubscriber` subscriptions receive them.

## 4. Connection Behavior

The generated client keeps the connection alive:

- **Lost connection:** the client reconnects every 5 seconds until it succeeds or `DisposeAsync()` is called.
- **After a reconnect:** a `WebSocketReconnectEvent` is published on the local event bus. Subscribe to it to reload state
  that may have changed while the client was offline.
- **Rejected token (401/403):** the client stops and does not retry, because the same token would fail again.
  `ConnectAsync` throws an `UnauthorizedAccessException`.
- **Connecting twice:** a second `ConnectAsync` while a connection is running is ignored with a warning.

On the server, a connection is only accepted when `IIdentityIdMapper` finds a user for the identity in the token.
Otherwise the socket is closed with `PolicyViolation` ("User is not registered").

## 5. The Tenant Channel

A channel named exactly `TenantChannel` has special behavior for multi-tenant applications: connections without a
`tenant_id` claim are closed, and connections are additionally grouped by tenant, so `Tenant` events can reach all
members of one tenant. See [Advanced Options](../customization/advanced-options.md#multi-tenancy).
