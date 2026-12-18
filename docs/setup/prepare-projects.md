---
sidebar_position: 2
title: Projects
---

# Project Setup

To use **ApiGeneratR**, structure your solution into (at least) three projects and register them in `.globalconfig`.

## 1. Project Structure

| Project         | `.globalconfig` entry             | Description                                                                                                |
|:----------------|:----------------------------------|:-----------------------------------------------------------------------------------------------------------|
| **Definitions** | `apigeneratr_project_definitions` | The shared API contract: requests, events and DTOs. Most of the infrastructure is generated here.          |
| **Handlers**    | `apigeneratr_project_handler`     | The application logic with the request handlers. The mediator implementation is generated here.            |
| **Client**      | `apigeneratr_project_clients`     | Any number of consuming applications, such as a Blazor, desktop or mobile frontend.                        |

The server host (the ASP.NET Core application that maps the endpoints) can be the handler project itself or a separate
project that references it, as in the example project (`Core.Host`).

---

## 2. Configure Project Files

Every project that contains attributes or consumes generated code references the generator as an analyzer:

```xml
<ItemGroup>
    <ProjectReference Include="..\ApiGeneratR\ApiGeneratR.csproj" OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
</ItemGroup>
```

### 2.1 Definitions Project

The generated endpoints and WebSocket infrastructure use ASP.NET Core types, so the definitions project uses the web
SDK, built as a library:

```xml title="Api.Definitions.csproj"
<Project Sdk="Microsoft.NET.Sdk.Web">

    <PropertyGroup>
        <TargetFramework>net11.0</TargetFramework>
        <Nullable>enable</Nullable>
        <ImplicitUsings>enable</ImplicitUsings>
        <OutputType>Library</OutputType>
    </PropertyGroup>

    <ItemGroup>
        <PackageReference Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" />
        <PackageReference Include="System.IdentityModel.Tokens.Jwt" />
    </ItemGroup>

    <ItemGroup>
        <ProjectReference Include="..\ApiGeneratR\ApiGeneratR.csproj" OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
    </ItemGroup>
</Project>
```

### 2.2 Handler Project

```xml title="Core.Application.csproj"
<ItemGroup>
    <PackageReference Include="Microsoft.Extensions.DependencyInjection" />
    <ProjectReference Include="..\Api.Definitions\Api.Definitions.csproj" />
    <ProjectReference Include="..\ApiGeneratR\ApiGeneratR.csproj" OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
</ItemGroup>
```

### 2.3 Client Project

```xml title="Presentation.Web.csproj"
<ItemGroup>
    <ProjectReference Include="..\Api.Definitions\Api.Definitions.csproj" />
    <ProjectReference Include="..\ApiGeneratR\ApiGeneratR.csproj" OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
</ItemGroup>
```

## 3. Add the ApiGeneratR Project

Copy the `ApiGeneratR` project from the [example repository](https://github.com/Khary92/Framework.ApiGeneratR) into
your solution.

A NuGet package would also be possible, but including the project directly gives you full control over the generator
source code and behavior.

:::warning Important
The generated attributes are `internal`. Every project that uses `[Request]`, `[Event]`, `[RequestHandler]` or
`[ApiConsumer]` therefore needs its own analyzer reference to the generator.
:::
