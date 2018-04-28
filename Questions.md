## [Implementing questions](Implementing-questions)
## `Select` extension method
The `Select` extension method allows the create a new question that modifies the result of the source question.

```csharp
var question = new PageUrl().Select(url => new Uri(url));
```