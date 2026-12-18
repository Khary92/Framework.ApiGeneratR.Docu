---
sidebar_position: 3
title: Dependencies
---

# Setup Project Dependencies

After creating your projects and configuring `.globalconfig`, link the projects together so that both client and server
can access the shared API definitions.

## 1. Link Project References

### Client → Definitions

The client projects need the definitions project to use the shared contracts and the generated client API.

```xml title="Presentation.Web.csproj"
<ItemGroup>
  <ProjectReference Include="..\Api.Definitions\Api.Definitions.csproj" />
</ItemGroup>
```

### Handlers → Definitions

The handler project implements the generated `I{Request}Handler` interfaces, which live in the definitions project.

```xml title="Core.Application.csproj"
<ItemGroup>
  <ProjectReference Include="..\Api.Definitions\Api.Definitions.csproj" />
</ItemGroup>
```

### Host → Handlers

The ASP.NET Core host maps the generated endpoints and registers the generated services, so it references the handler
project (and through it the definitions project).

:::info Dependency Flow
The definitions project is the **single source of truth**. Client and server depend on it, but never on each other.
:::

## 2. Build the Solution

```bash
dotnet build
```

The build should complete without errors. If generated types such as `IApiContainer` or `IMediator` are missing, check
that:

- the assembly names in `.globalconfig` are correct
- every project that uses ApiGeneratR attributes references the generator as an analyzer
- the definitions project contains **at least one request and one event**. The client API is only generated when both
  exist, and the event infrastructure reports an error when there are no events at all.
