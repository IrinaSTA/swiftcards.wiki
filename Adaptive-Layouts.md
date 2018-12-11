## Using a Stack View

* UIStackView provides a streamlined interface for laying out some views in a column or row: click `embed in->stack view`
* Uses something called **Auto Layout**, which calculates the size and position of the views it manages for different screens.
* Can then click 'Add New Constraints' to change how the items in this stack relate to eachother


## Styling a storyboard Scene

* Use auto layout to describe rules which will mean that you can move objects as one unit to keep things aligned correctly
* You can centre something within a region
* iPhone X and above the safe region needs to be considered
* The list of views in your controller dictates how they show on the page, the topmost is at the back and the bottom is at the front
* You can then create rules that will carry over different device types 
* You can add constraints of height and width as well as pixels as buffers between objects
* If you want something to resize for screen size then use the buffer limits
* Vary for traits allows you to vary display for a single category of device