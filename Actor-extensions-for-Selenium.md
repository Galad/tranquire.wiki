## `HighlightTargets`
You can highglight the html elements in a page when they are being resolved. It is useful when debugging a test.

    var actor = new Actor("John").HighlightTargets()

## `SlowSelenium`
You can slow down the actions that uses Selenium. It is useful to use this feature with `HighlighTargets` in order to properly see the elements highlighting.

    var actor = new Actor("John").SlowSelenium(TimeSpan.FromSeconds(1))

## `TakeScreenshots`
You can take a Screenshot after each Selenium action.

    var actor = new Actor("John").TakeScreenshots("Add a todo item")