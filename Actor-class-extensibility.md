# `WithReporting`
You can add reporting to all actions by using the WithReporting extension method on the actor. You need to provide an implementation of `IObserver<ActionNotification>` that is called on each notification. You can also provide a `IObserver<string>` that uses a default renderering of a `ReportingInfo` object to a string notification message.

## Using a `IObserver<string>`
The following example reports all the notifications to a `ConsoleObserver`, which writes its standard output (see [System.Console](https://docs.microsoft.com/fr-fr/dotnet/api/system.console?view=netframework-4.7.2)) :

```csharp
var actor = new Actor("John").WithReporting(new ConsoleObserver());
```
Tranquire provides the following observers of string:
* `ConsoleObserver` (only for .NET framework projects)
* `TraceObserver` (only for .NET framework projects)
* `DebugObserver`
You can create your own just by implementing `IObserver<string>`.

## Using a `IObserver<ActionNotification>`
You can pipe the result of a `ReportingInfo` to one of the `IObserver<string>` implementation. You might want to do that if you want to provide a custom notificiation message format.
```csharp
var actor = new Actor("John").WithReporting(
                              new RenderedReportingObserver(
                                   observer,
                                   notification => GetNotificationMessage(notification)
                                   )
                              );
```
By default, tranquire uses the [`RenderedReportingObserver.DefaultRenderer`](https://github.com/Galad/tranquire/blob/c9f7bd7c9b8c49f5e9aa76563bc5051ef6e0735d/src/Tranquire/Reporting/RenderedReportingObserver.cs#L68) function to create the messages.