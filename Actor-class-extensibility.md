## `WithReporting`
You can add reporting to all actions by using the WithReporting extension method on the actor. You need to provide an implementation of IObserver<ReportingInfo> that is called on each notification. You can also provide a IObserver<string> that uses a default renderering of a ReportingInfo object to a string.

The following example reports all the action to a InMemoryObserver, which writes its information in the provided StringBuilder :

```csharp
var actor = new Actor("John").WithReporting(new InMemoryObserver(_reportingStringBuilder));
```