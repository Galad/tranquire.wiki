# UI models
UI models allows to map elements of the user interfaces to .NET classes easily. This is useful if you have multiple elements on the user interface that makes sense to group in a an object. For instance you can represent a list of github issues, composed of a title, author, creation date and so on in a list of `Issue` objects.

![Issues](images/Issues.PNG) -> `public class Issue { public string Title { get; set; } }`

