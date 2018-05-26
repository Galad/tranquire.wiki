## [Implementing questions](Implementing-questions)
## `Select` extension method
The `Select` extension method allows the create a new question that modifies the result of the source question.

```csharp
var question = new PageUrl().Select(url => new Uri(url));
```

## `Questions.FromResult`
`Questions.FromResult` can create a question that returns always the same result.

```csharp
var action = Questions.FromResult("test");
```

## `Questions.Create`
`Actions.Create` can be used to create a question without having to implement an `IQuestion` interface.

```csharp
var action = Questions.Create("Get items", actor => 
{
    return actor.AskFor(TextContent.Of(ToDoItemTarget).Value));
});
```