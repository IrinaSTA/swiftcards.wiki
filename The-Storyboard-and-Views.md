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

* The flow of an iOS app is determined by **events**: system events and user actions. This is known as **event-driven programming**.
  * It's therefore important to identify exactly which actions a user can perform and what happens in response to them.
* An **action method** is a piece of code that gets run when a given event occurs in the app: e.g. update the UI, manipulate some data
* To create an action, CTRL-drag a storyboard object into the viewcontroller (just like you would for an outlet), and in the resulting pop up you can name the function and specify what types of objects can connect to the action.
* Typically we'll be using the **target-action** design pattern: interacting with one object (e.g. a button) causes it to send a message (e.g. what action to call) to a target object (e.g. the viewcontroller).

## Styling a storyboard Scene
* Use auto layout to describe rules which will mean that you can move objects as one unit to keep things aligned correctly
* You can centre something within a region
* iPhone X and above the safe region needs to be considered
* The list of views in your controller dictates how they show on the page, the topmost is at the back and the bottom is at the front
* You can then create rules that will carry over different device types 
* You can add constraints of height and width as well as pixels as buffers between objects
* If you want something to resize for screen size then use the buffer limits
* Vary for traits allows you to vary display for a single category of device

## Accepting User Input
* When working with user input you need a **delegate**
* A delegate is an object that works on behalf of or in conjunction with another object
* In this case the delegate is the text field and that communicates with the text the user is typing
