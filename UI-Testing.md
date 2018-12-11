# UI Testing

### Basic Test
* Create a function with the test name within a target
* Find text on a page using let test =  app.staticTexts[“Hi there”]
* Make an assertion using XCTAssert(text.exists)

### Interacting with the page
* A good resource for the methods available here is https://developer.apple.com/documentation/xctest/xcuielement
* Find a text field using let field = app.textFields[“fieldName”]
* Enter text to the field using field.tap() then field.type(“XYZ”)
* Note that you will need to edit the text fields details using the menu item highlighted below
* You need to create an accessibility to give a name to the field
* Ensure that Accessibility is enabled
* Tap a butting using app.buttons[“Submit”].tap()