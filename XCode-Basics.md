## Basic components of a swift app

### The App Delegate

* Probably don't override this unless necessary.
* Creates the window where the app content is drawn
* Provides a place to respond to state transitions within the app
* Creates entry point to app, and run loop that delivers inputs events to the app.
* `@UIApplicaitonMain` calls the UIApplicationMain function and passes the delegate's class name as the name of the delegate class - the system will then create an application object from this.
- The *application object* is responsible for managing the life cycle of the app.
- `window` variables references window.
  * the window is at the root of the app's view hierarchy, and is where all the app content gets drawn
- the functions of the class (e.g. `applicationWillResignActive`) determine what happens upon various events; can override defaults to add custom behaviours.

## ViewController

* Custom subclass of the basic UIViewController that we can override.

