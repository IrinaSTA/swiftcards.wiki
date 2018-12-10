# The Storyboard

* A visual representation of the app's UI, showing screens ('scenes') and transitions between them.
* Can open the storyboard in the **interface builder**, and build a basic UI in a nice interactive way.
* Each 'scene' in the storyboard represents one screen of content, and typically one view controller.

## Views

* Elements that appear in the user interface.
* All view objects belong to the UIView class or one of its subclasses (e.g. UITextField).
* The **object library** has a list of objects you can drag onto your scene.
* Click an element and use the **attributes inspector** in the utility area to edit things like text, colour, etc.

## The View Hierarchy

* Defines the layout of views relative to other views (subviews/superviews).
* Top of hierarchy (`View`) is known as the **content view**

## View Controllers

### Roles
* Manage a single content view, with its hierarchy of subviews.
* Co-ordinate flow of info between the model and the views.
* Manage the **lifecycle** of content views
* Implement behaviour to respond to user input

### Using view controllers

* We will create a custom subclass of UIViewController, and connect it to a scene in our storyboard using the **identity inspector**

### Outlets

* An **outlet** is a way to reference objects in our interface from source code files. It is a property of a viewcontroller class.
  * We only need to add outlets for objects if we plan to access or modify them in our code.
* To make an outlet to a UI element in a viewcontroller, hold CTRL and literally drag the element from the scene into your viewcontroller code at the point where you want the variable to be defined; then give it a name in the resulting pop-up.

### Actions


