## View Controllers
* Implement behaviour to coordinate the view with the model
* The Identity Inspector in Xcode allows you to edit properties such as the class that an object belongs to 
* Communication between the model and the view is made by defining connections (outlets and actions) between the storyboard and controller

### Outlets
* Outlets are references to UI elements. If you want to take a users input from a text field you will need to create an outlet for it first so that it can be used
* These are created by ctrl-dragging from the piece of the UI to the controller
* These create a new property which should be put in the controller under a heading //MARK: Properties

### Action Methods
* Often referred to as actions
* These are used to specify which actions a user can have and what happens as a response
* Essentially they are a piece of code linked to an event
* You can create generic methods in another section of the controller to call in the action
* These are created by ctrl-dragging from the piece of the UI to the controller
* Should be put in the controller under a heading //MARK: Actions

## Taking User Input from the View
* Text field inputs are seen as a string so we will need to convert to an integer before we can actually use it for anything
* You would need to put the method to handle the input in the controller

### Adding functionality to the return key
* Ensure that you view controller inheritts from UITextFieldDelegate
* Use text field should return method and return true. This is not going to change the actual behaviour by itself, just some of the logic behind the decision
* You then need to tell the text field that we are finished with it when the return key is tapped. To do this you will need to use the resign first responder method of the field

## Delegates
* When working with user input you need a **delegate**
* A delegate is an object that works on behalf of or in conjunction with another object
* In this case the delegate is the text field and that communicates with the text the user is typing