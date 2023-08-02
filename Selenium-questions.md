Selenium questions allow you to retrieve values from the web browser.

# Selenium questions features
All Selenium questions inherit from the `UIState<T>` abstract class. They have common properties and methods.

## Singe / Many
When creating the question, it will search for a single element matching the target by default.
```html
<div>Hello, world</div>
<div>Hello, folks</div>
```

```csharp
actor.AsksFor(TextContent.Of(target));
// returns "Hello, world"
```

You can also request for all the elements matching the target using the `Many` method.
```csharp
actor.AsksFor(TextContent.Of(target).Many());
// returns ["Hello, world", "Hello, folks"]
```

## Conversion methods
A text in the UI interface may represent type other than string, for instance an integer.<br>
You can convert the value to another type using some of the extension methods.
```html
<div>Hello, world</div>
```

# Classes
Returns the CSS classes of an element.

# CssValue
# Element
# Enabled
# HtmlAttribute
# Page.Title
# Page.Url
# Page.Html
# Presence
# Selected
# SelectedValue
# SelectedValues
# Text
# Value
# Visibility