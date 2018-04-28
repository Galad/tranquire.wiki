You can find more details on actions here:
## [Implementing actions](Implementing-actions)
## [CompositeAction](CompositeActions)
## [ActionBuilder](ActionBuilder)
## `If` extension method
The `If` extension method allows to execute the given action only if the predicate passed in argument is true.

```csharp
var action = Click.On(button).If(() => true);
var action = Click.On(button).If((WebBrowser webBrowser) => webBrowser.Url().Contains(something));
```

## `Actions.Empty` action
`Actions.Empty` represents an action that has no effect.
## `Actions.FromResult`
`Actions.FromResult` can create an action that has not effect, and returns always the same result.

```csharp
var action = Action.FromResult("test");
```

## `Actions.Create`
`Actions.Create` can be used to create an action without having to implement an `IAction` interface.

```csharp
var action = Actions.Create("Add an item", actor => 
{
    actor.Execute(Click.On(ItemTextArea));
    actor.Execute(Enter.TheValue(this.item.Name));
    actor.Execute(Click.On(AddButton));
});
```