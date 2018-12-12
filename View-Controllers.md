## View Controllers
* Implement behaviour to coordinate the view with the model
* The Identity Inspector in Xcode allows you to edit properties such as the class that an object belongs to 
* Communication between the model and the view is made by defining connections (outlets and actions) between the storyboard and controller

### View controllers for multiple scenes
* If you have multiple scenes it is a good idea to have multiple view controllers. You can create new by creating a new cocoa touch file. 
* Ensure that your scene is linked to the new view controller class or you won't be able to create outlets or actions!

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

## Creating a clickable image

### What is UIGestureRecogniser?
Provide a default implementation for common gestures (taps, pinches, swipes etc). When you create a gesture recogniser you specify a callback function that sends you updates about the gesture (when it starts, ends or changes). You then need to add the gesture recogniser to the view (only one) so that when a user interaction occurs it can check for a function to handle it.

There is a special view object that handles swipes (called pan gesture recognizer) and needs to be layered over your UIImage.

For tapping an image you would use the tap gesture recogniser object. 

### Using tapGesture
* First you need to drag a UITapGestureRecognizer onto your UIImageView in Storyboard.
* Then you create the IBAction you want to run in your code with @IBAction func imageClicked(_ sender: Any) {} 
* Next you need to connect the UITapGestureRecognizer to the IBAction in your class by selecting the gesture recognizer in the Document Outline, then switching to the Connection Inspector Tab and dragging the Sent Actions -> Selector to your UIViewController where you then select the appropriate action you created previously.
* Finally you have to set the checkbox User Interaction Enabled on the image view.