<!-- template:package-header -->
# NCode.Mediator.Abstractions

[![CI](https://github.com/NCodeGroup/Mediator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/NCodeGroup/Mediator/actions/workflows/ci.yml?query=branch%3Amain) [![Target framework](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fraw.githubusercontent.com%2FNCodeGroup%2FMediator%2Fmain%2FNCode.Mediator.Abstractions%2FNCode.Mediator.Abstractions.csproj&query=%2F%2FTargetFramework%20%7C%20%2F%2FTargetFrameworks&label=target&logo=dotnet&color=512BD4)](https://www.nuget.org/packages/NCode.Mediator.Abstractions#supportedframeworks-body-tab) [![License](https://img.shields.io/github/license/NCodeGroup/Mediator)](https://github.com/NCodeGroup/Mediator/blob/main/LICENSE.txt)
<!-- /template:package-header -->

The contracts of [NCode.Mediator](https://www.nuget.org/packages/NCode.Mediator/): commands, handlers, middleware, pre- and post-processors, exception handlers and exception listeners. It holds only interfaces, so an assembly can define its commands and handlers without depending on the mediator's implementation.

## Installation

```shell
dotnet add package NCode.Mediator.Abstractions
```

The application that dispatches the commands references [NCode.Mediator](https://www.nuget.org/packages/NCode.Mediator/) and registers it with `services.AddMediator()`.

## Quick start

Define a command and its handler:

```csharp
public readonly struct SendEmailCommand : ICommand
{
    public required string To { get; init; }
    public required string Subject { get; init; }
}

public class SendEmailHandler : ICommandHandler<SendEmailCommand>
{
    public ValueTask HandleAsync(SendEmailCommand command, CancellationToken cancellationToken)
    {
        // Send the email...
        return ValueTask.CompletedTask;
    }
}
```

The application registers the handler, such as with `services.AddScoped<ICommandHandler<SendEmailCommand>, SendEmailHandler>()`. A command that returns a response implements `ICommand<TResponse>`, and its handler `ICommandResponseHandler<TCommand, TResponse>`.

## Links

- [Source and documentation](https://github.com/NCodeGroup/Mediator)
- [Changelog](https://github.com/NCodeGroup/Mediator/blob/main/CHANGELOG.md)
- [License](https://github.com/NCodeGroup/Mediator/blob/main/LICENSE.txt): Apache-2.0
