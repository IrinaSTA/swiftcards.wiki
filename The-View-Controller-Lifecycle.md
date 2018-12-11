# The View Controller Lifecycle

* Any instance of UIViewController or its subclasses has certain methods that get called at different times. 

![Lifecycle Diagram](https://developer.apple.com/library/archive/referencelibrary/GettingStarted/DevelopiOSAppsSwift/Art/WWVC_vclife_2x.png)

## Lifecycle methods
* `viewDidLoad()` - called when the associated content view has loaded from a storyboard; typically only called once. Use for initial setup, when you need to guarantee that all outlets have valid values.
* `viewWillAppear()` - called just _before_ the content view is added to the app's view hierarchy. Use for anything that must occur just before the content is presented on screen.
* `viewDidAppear()` - called just after the above. Use for stuff that needs to happen as soon as the view is presented, e.g. fetching data, showing animation.
* `viewWillDisappear()` - called just before the content view is removed from the view hierarchy. Use for cleanup tasks, e.g. resigning first responder status.
* `viewDidDisappear()` - called just after the content view has been removed. Use for additional teardown.