---
sidebar_position: 4
title: Diagnostics
---

# Diagnostics

ApiGeneratR reports problems as build errors, so a broken contract never reaches runtime.

## Analyzers

| Id               | Message                                         | Fix                                                                                                         |
|:-----------------|:------------------------------------------------|:------------------------------------------------------------------------------------------------------------|
| `AUTHANALYZE001` | The profile '…' is not configured - Allowed profiles are: …  | Use a profile from `apigeneratr_auth_profiles`, `AllowAnonymous` or `Default` in `[Request]`.                |
| `APIANALYZE01`   | The target '…' is not configured. Allowed target channels are: … | Use `Single`, `Tenant` or a profile from `apigeneratr_auth_profiles` as the target of `[Event]`.             |

## Generator Errors

When a generator cannot produce code, it reports the reason as an error:

| Id              | Source                            | Common causes                                                                                     |
|:----------------|:----------------------------------|:--------------------------------------------------------------------------------------------------|
| `EVENTGEN001`   | Event generation                  | No event in the definitions project ("No events to generate"); an unknown event target.          |
| `WEBSOCKGEN001` | Mediator generation (`SourceMediator`) | Unexpected errors while generating the mediator from the handlers. The message names the cause. |
| `GEN001`        | Endpoints, WebSockets, `[ApiConsumer]` | Missing `apigeneratr_com_channels`; a channel whose auth profile is not configured.            |
| `GEN002`        | Client API generation             | Problems while generating the API container or senders.                                           |

## Typical Compile Errors

| Symptom                                                         | Cause                                                                                              |
|:----------------------------------------------------------------|:---------------------------------------------------------------------------------------------------|
| `IApiContainer`, `IMediator` or `I{Request}Handler` not found   | Wrong assembly name in `.globalconfig`, or the project has no analyzer reference to the generator. |
| `Handle{Event}Async` does not exist                             | An event listed in `[ApiConsumer]` has no handler method.                                          |
| `Missing partial modifier`                                      | Events and `[ApiConsumer]` classes must be `partial`.                                              |
| Required member `SingleId` / `TenantId` must be set             | `Single` and `Tenant` events need their receiver.                                                  |
| `ApiGeneratR.Attributes` not found                              | The project does not reference the generator as an analyzer.                                       |
