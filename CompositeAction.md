A composite action, represented by the abstract class `CompositeAction` is an action that is composed of multiple actions.
You can inherit from it to create more complex actions, just by passing a array of actions.

Here is an example:

    public class AddToDoItemTest : CompositeAction
    {
        public AddToDoItemTest(string title) :
            base(Enter.TheValue(title).Into(ToDoPage.NewToDoItemInput),
                 Hit.Enter().Into(ToDoPage.NewToDoItemInput)
                )
        {
        }

        public override string Name => "Add an item";
    }

You can also create an instance of a composite action without creating a new class, using `DefaultCompositeAction`:

            var action = new DefaultCompositeAction(
                "Add an item",
                Enter.TheValue(title).Into(ToDoPage.NewToDoItemInput),
                Hit.Enter().Into(ToDoPage.NewToDoItemInput)
                );