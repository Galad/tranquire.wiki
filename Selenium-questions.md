- [Selenium questions features](#selenium-questions-features)
  - [Singe / Many](#singe--many)
  - [Conversion methods](#conversion-methods)
  - [Conversion culture](#conversion-culture)
- [Questions](#questions)
  - [Classes](#classes)
  - [CssValue](#cssvalue)
  - [Element](#element)
  - [Enabled](#enabled)
  - [HtmlAttribute](#htmlattribute)
  - [Presence](#presence)
  - [Selected](#selected)
  - [SelectedValue](#selectedvalue)
  - [SelectedValues](#selectedvalues)
  - [TextContent](#textcontent)
  - [Value](#value)
  - [Visibility](#visibility)
  - [Page.Title](#pagetitle)
  - [Page.Url](#pageurl)
  - [Page.Html](#pagehtml)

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
You can convert the value to another type using some of the conversion methods.
```html
<div>549</div>
```
```csharp
actor.AsksFor(TextContent.Of(target).AsInteger());
// returns 549
```

The available conversion methods are
- `AsInteger`
- `AsBoolean`
- `AsDateTime`
- `AsDouble`
- `AsEnum`
- `AsText`

You can also create your own conversion by implementing `IConverter<TSource, TConverter>`.

## Conversion culture
When using a conversion, you can specify the culture used to parse the text. For instance, when a text value "3,6" is converter to a double, you can specify that it should be parse with the french culture.

```html
<div>3,6</div>
```
```csharp
actor.AsksFor(TextContent.Of(target).WithCulture(CultureInfo.GetCultureInfo("fr-FR")));
// returns 3.6
```

# Questions
Here are the available Selenium questions
**The type of this question is `ImmutableArray<string>`.**
## Classes
Returns the CSS classes of an element.
```html
<div class="important completed">Do something important</div>
```
```csharp
actor.AsksFor(Classes.Of(target));
// returns ["important", "completed"]
```

## CssValue
Returns the CSS classes of an element.
**The type of this question is `string`.**
```html
<div style="font-style: italic">Do something important</div>
```
```csharp
actor.AsksFor(CssValue.Of(target).AndTheProperty("font-size"));
// returns "italic"
```

## Element
Returns Selenium `IWebElement` matching the `ITarget`.
**The type of this question is `IWebElement`.**
```html
<div>element</div>
```
```csharp
actor.AsksFor(Element.Of(target));
// returns an IWebElement object corresponding to <div>element</div>
```

## Enabled
Returns a boolean value that is `true` when the element is enabled and `false` when it is disabled.
**The type of this question is `boolean`.**
```html
<input disabled="disabled">Hello, folks</div>
```
```csharp
actor.AsksFor(Enabled.Of(target));
// returns false
```

## HtmlAttribute
Returns a the value of an attribute of an HTML element.
**The type of this question is `string`.**
```html
<div data="abc">Hello, folks</div>
```
```csharp
actor.AsksFor(HtmlAttribute.Of(target));
// returns "abc"
```

## Presence
Returns a boolean value indicating if the target is present in the DOM.
**The type of this question is `boolean`.**
```csharp
actor.AsksFor(Presence.Of(targetThatDoesNotExist));
// returns false
```

## Selected
Returns a boolean value indicating whether the selectable `input` target (such as a checkbox) is selected or not.
**The type of this question is `boolean`.**
```html
<input type="checkbox" name="item1" value="Item 1" checked="checked">
```
```csharp
actor.AsksFor(Selected.Of(target));
// returns true
```

## SelectedValue
Returns the selected value of a `<select>` element.
**The type of this question is `string`.**
```html
<select>
  <option value="value1" selected="selected" />
  <option value="value2" />
</select>
```
```csharp
actor.AsksFor(SelectedValue.Of(target));
// returns "value1"
```

## SelectedValues
Returns the selected values of a `<select>` element.
**The type of this question is `string[]`.**
```html
<select>
  <option value="value1" selected="selected" />
  <option value="value2" selected="selected" />
</select>
```
```csharp
actor.AsksFor(SelectedValues.Of(target));
// returns ["value1", "value2"]
```

## TextContent
Returns the text content of an element.
**The type of this question is `string`.**
```html
<div>Hello, folks</div>
```
```csharp
actor.AsksFor(TextContent.Of(target));
// returns "Hello, folks"
```

## Value
Returns the value of an input element.
**The type of this question is `string`.**
```html
<input value="value1" />
```
```csharp
actor.AsksFor(Value.Of(target));
// returns "value1"
```

## Visibility
Returns whether the element is visible or not.
**The type of this question is `boolean`.**
```html
<div style="display: none">Hello, folks</div>
```
```csharp
actor.AsksFor(Visibility.Of(target));
// returns false
```

## Page.Title
Returns a the HTML page title.
```html
<head>
  <title>This is the page</title>
```
```csharp
actor.AsksFor(Page.Title());
// returns "This is the page"
```

## Page.Url
Returns the current page URL.
```csharp
actor.When(Navigate.To("https://www.google.com"));
actor.AsksFor(Page.Url());
// returns "https://www.google.com"
```

## Page.Html
Returns the page source code.
```html
<html>
<body>
  <div>Hello, folks</div>
</body>
</html>
```
```csharp
actor.AsksFor(Page.Html());
// returns "<html>
<body>
  <div>Hello, folks</div>
</body>
</html>"
```