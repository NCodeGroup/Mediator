<!-- template:package-header -->
# NCode.Mediator

[![CI](https://github.com/NCodeGroup/Mediator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/NCodeGroup/Mediator/actions/workflows/ci.yml?query=branch%3Amain) [![Target framework](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fraw.githubusercontent.com%2FNCodeGroup%2FMediator%2Fmain%2FNCode.Mediator%2FNCode.Mediator.csproj&query=%2F%2FTargetFramework%20%7C%20%2F%2FTargetFrameworks&label=target&logo=dotnet&color=512BD4)](https://www.nuget.org/packages/NCode.Mediator#supportedframeworks-body-tab) [![License](https://img.shields.io/github/license/NCodeGroup/Mediator)](https://github.com/NCodeGroup/Mediator/blob/main/LICENSE.txt)
<!-- /template:package-header -->

A lightweight, high-performance mediator library for .NET that implements the mediator pattern with support for commands, queries, middleware pipelines, and comprehensive exception handling.

## Installation

```shell
dotnet add package NCode.Mediator
```

To define commands and handlers in an assembly that doesn't depend on the mediator itself, reference [NCode.Mediator.Abstractions](https://www.nuget.org/packages/NCode.Mediator.Abstractions/) there instead.

## Quick start

Register the mediator:

```csharp
services.AddMediator();
```

Define a command and its handler:

```csharp
public readonly struct GetUserQuery : ICommand<User>
{
    public required int UserId { get; init; }
}

public class GetUserHandler : ICommandResponseHandler<GetUserQuery, User>
{
    public ValueTask<User> HandleAsync(GetUserQuery command, CancellationToken cancellationToken)
    {
        return ValueTask.FromResult(new User { Id = command.UserId });
    }
}
```

Register the handler:

```csharp
services.AddScoped<ICommandResponseHandler<GetUserQuery, User>, GetUserHandler>();
```

Dispatch it:

```csharp
var user = await mediator.SendAsync<GetUserQuery, User>(new GetUserQuery { UserId = 123 }, cancellationToken);
```

Pre- and post-processors, middleware, exception listeners and handlers, and priority ordering are described in the [repository's README](https://github.com/NCodeGroup/Mediator#readme).

## Links

- [Source and documentation](https://github.com/NCodeGroup/Mediator)
- [Changelog](https://github.com/NCodeGroup/Mediator/blob/main/CHANGELOG.md)
- [License](https://github.com/NCodeGroup/Mediator/blob/main/LICENSE.txt): Apache-2.0
