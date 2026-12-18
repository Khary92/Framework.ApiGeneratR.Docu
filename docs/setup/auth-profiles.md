---
sidebar_position: 4
title: Auth Profiles
---

# Setting up Auth Profiles

Auth profiles connect requests and event channels to ASP.NET Core authorization policies. A request declares the
profile it needs, and the generated endpoint calls `.RequireAuthorization("<Profile>")` for it.

## 1. Define Auth Profiles

Auth profiles are configured in `.globalconfig` as a comma-separated list.

```ini title=".globalconfig"
apigeneratr_auth_profiles = User,Admin
```

`AllowAnonymous` is always available and does not need to be configured. Requests using it are mapped with
`.AllowAnonymous()`.

## 2. Register the Matching Policies

Each profile name must match an authorization policy with **exactly the same name**.

```csharp title="Program.cs"
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("User", policy => policy.RequireRole("user"));
    options.AddPolicy("Admin", policy => policy.RequireRole("admin"));
});
```

:::warning
A missing policy is only noticed at runtime: ASP.NET Core throws when the first request reaches an endpoint whose policy
does not exist. Register a policy for **every** configured profile, including profiles that are only used by event
channels.
:::

## 3. Use a Profile

Pass the profile as the second argument of the `[Request]` attribute:

```csharp
[Request("change-password", "User", RequestType.Command)]
public record ChangePasswordCommand(string OldPassword, string NewPassword, Guid IdentityId = default)
    : RequestResponseTag<CommandResponse>;
```

Event channels reference a profile as well, see [Event Channels](./channels.md).

## 4. Compile-Time Checks

ApiGeneratR ships an analyzer that validates the profile of every request:

| Diagnostic       | Meaning                                                                                       |
|:-----------------|:----------------------------------------------------------------------------------------------|
| `AUTHANALYZE001` | The profile used in `[Request]` is not listed in `apigeneratr_auth_profiles` (build error).   |

Besides the configured profiles, the analyzer also accepts `AllowAnonymous` and `Default`. `Default` is mapped like any
other profile, so it needs a policy named `Default`.

The profile of an event channel is checked while generating: a channel whose profile is not configured fails the build
with `GEN001` ("Auth profile not found for channel").

See [Diagnostics](../customization/diagnostics.md) for all messages.
