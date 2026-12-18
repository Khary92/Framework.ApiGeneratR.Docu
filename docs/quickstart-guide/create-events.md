---
sidebar_position: 4
title: Defining Events
---

# Defining Events

While requests flow from the client to the server, **events** are pushed from the server to clients in real time over
WebSockets. Use them to tell clients that something changed.

## 1. The `Event` Attribute

Every event is a `partial record` decorated with `[Event(eventType, target)]`:

```csharp title="MessageReceivedEvent.cs"
using ApiGeneratR.Attributes;

namespace Api.Definitions.Events.Message;

[Event("message-received", "Single")]
public partial record MessageReceivedEvent(
    Guid Id,
    string ConversationId,
    Guid OriginUserId,
    string Text,
    DateTime TimeStamp);
```

| Parameter   | Description                                                                                       |
|:------------|:--------------------------------------------------------------------------------------------------|
| `eventType` | Identifier used to serialize and dispatch the event. It must be unique across the solution.       |
| `target`    | Who receives the event, see below. Checked at compile time by the `APIANALYZE01` analyzer.         |

The record must be `partial`, because the generator adds members to it.

## 2. Event Targets

| Target           | Receivers                                                    | Generated member                       |
|:-----------------|:-------------------------------------------------------------|:---------------------------------------|
| `"Single"`       | All connections of one user, on any channel                  | `required Guid SingleId { get; init; }` |
| `"Tenant"`       | All members of one tenant connected to `TenantChannel`       | `required Guid TenantId { get; init; }` |
| an auth profile  | Everyone connected to the channel `<Profile>Channel`         | –                                      |

For `Single` and `Tenant`, the receiver is a required property, so the compiler makes sure you set it:

```csharp
var @event = new MessageReceivedEvent(message.Id, message.ConversationId, message.OriginUserId, message.Text,
    message.TimeStamp)
{
    SingleId = targetUserId // the domain user id, as returned by IIdentityIdMapper
};
```

For a profile target such as `"User"`, the event is broadcast to the channel `UserChannel`. That channel must exist in
`apigeneratr_com_channels`, see [Event Channels](../setup/channels.md).

## 3. Sending an Event

The generator adds a `Send` method that wraps the event in an envelope and sends it to its target:

```csharp
await @event.Send(eventSender);
```

Every event also implements the generated `IWebsocketEvent` interface, so collected events can be sent together:

```csharp
IEnumerable<IWebsocketEvent> events = CollectEvents();
await Task.WhenAll(events.Select(e => e.Send(eventSender)));
```

## 4. Receiving an Event

On the client, the `IEventReceiver` deserializes incoming events and publishes them on the local event bus. Handle them
in an [`[ApiConsumer]`](./create-client-service.md) class:

```csharp
[ApiConsumer(typeof(MessageReceivedEvent))]
public partial class MessageService
{
    private Task HandleMessageReceivedEventAsync(MessageReceivedEvent @event)
    {
        // update state
        return Task.CompletedTask;
    }
}
```

:::info Recommendation
Keep events small and use them to describe what changed. Clients can load more data with a query when they need it.
:::
