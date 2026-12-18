---
sidebar_position: 1
title: Global Files
---

# Add Global Files

Before configuring your individual projects, create the global files required by the solution.

## 1. Central Package Management

In the root of your solution, create a file named `Directory.Packages.props`.

This file enables **Central Package Management (CPM)**, providing consistent package versions across projects and
reducing version conflicts. While optional, CPM is strongly recommended in modularized solutions.

### Configuration

These are the versions the example project uses. Newer versions are fine, but check them for breaking changes.

```xml title="Directory.Packages.props"
<Project>
    <PropertyGroup>
        <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    </PropertyGroup>

    <ItemGroup>
        <!-- Source generator -->
        <PackageVersion Include="Microsoft.CodeAnalysis.CSharp" Version="4.11.0"/>
        <PackageVersion Include="Microsoft.CodeAnalysis.Analyzers" Version="3.11.0"/>
        <PackageVersion Include="PolySharp" Version="1.15.0"/>

        <!-- Dependency injection -->
        <PackageVersion Include="Microsoft.Extensions.DependencyInjection" Version="11.0.1"/>

        <!-- Identity and authentication -->
        <PackageVersion Include="Microsoft.Extensions.Identity.Stores" Version="11.0.1"/>
        <PackageVersion Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="11.0.1"/>
        <PackageVersion Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="11.0.1"/>
        <PackageVersion Include="System.IdentityModel.Tokens.Jwt" Version="8.25.0"/>
    </ItemGroup>
</Project>
```

:::tip
The generator project itself targets `netstandard2.0` (a requirement for Roslyn source generators). Your own projects
can target any modern .NET version; the example project uses `net11.0`.
:::

## 2. Global Generator Configuration

ApiGeneratR is configured through a `.globalconfig` file in the root of your solution. It tells the generator which
project plays which role and switches optional features on or off.

```ini title=".globalconfig"
is_global = true

# Projects (use the assembly names)
apigeneratr_project_clients = Presentation.Web,Presentation.Desktop
apigeneratr_project_definitions = Api.Definitions
apigeneratr_project_handler = Core.Application

# Auth profiles, each one needs an authorization policy with the same name
apigeneratr_auth_profiles = User,Admin

# Event channels as <ChannelName>:<AuthProfile>
apigeneratr_com_channels = UserChannel:User,AdminChannel:Admin

# Let an IRequestExceptionHandler turn handler exceptions into responses
apigeneratr_mediator_exception_handler = false

# Throw when a request that needs authorization is sent without a token
apigeneratr_throws_on_missing_token = false

# Logging
apigeneratr_log_mediator = true
apigeneratr_log_websocket = true
apigeneratr_log_clientapi = true
```

### Option Reference

| Option                                   | Required | Default | Description                                                                                                                                                                                            |
|:-----------------------------------------|:--------:|:-------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `apigeneratr_project_definitions`        |   yes    |    –    | Assembly name of the [definitions project](./prepare-projects.md). Endpoints, the mediator interface, WebSocket infrastructure and the client API are generated here.                                  |
| `apigeneratr_project_handler`            |   yes    |    –    | Assembly name of the project that contains the [request handlers](../quickstart-guide/create-request-handler.md). The `SourceMediator` and `AddGeneratedHandlerServices()` are generated here.         |
| `apigeneratr_project_clients`            |   yes    |    –    | Comma-separated assembly names of all client projects. Only in these projects `[ApiConsumer]` classes are completed.                                                                                    |
| `apigeneratr_com_channels`               |   yes    |    –    | Comma-separated event channels as `Name:AuthProfile`. Each channel becomes a WebSocket endpoint. The build fails if this entry is missing. See [Event Channels](./channels.md).                        |
| `apigeneratr_auth_profiles`              |    no    |  empty  | Comma-separated auth profiles. `AllowAnonymous` is always available. See [Auth Profiles](./auth-profiles.md).                                                                                          |
| `apigeneratr_mediator_exception_handler` |    no    | `false` | Routes exceptions thrown by handlers to an `IRequestExceptionHandler` you register. See [Advanced Options](../customization/advanced-options.md#exception-handling).                                  |
| `apigeneratr_throws_on_missing_token`    |    no    | `false` | Generated request senders throw an `InvalidOperationException` instead of sending a request without a token.                                                                                           |
| `apigeneratr_log_mediator`               |    no    | `false` | Logs every handled request and every handler error in the `SourceMediator`.                                                                                                                            |
| `apigeneratr_log_websocket`              |    no    | `false` | Logs WebSocket connections and every event the server sends.                                                                                                                                          |
| `apigeneratr_log_clientapi`              |    no    | `false` | Logs outgoing requests and incoming events on the client.                                                                                                                                             |

Boolean options are only enabled by the exact value `true`.

:::warning Important
Use the exact assembly names of your projects. A typo does not fail the build, the generator simply produces nothing
for that project, which then shows up as missing types such as `IMediator` or `IApiContainer`.
:::
