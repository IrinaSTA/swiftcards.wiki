## Getting familiar with Xcode
Xcode includes everything you need to create an app. It organizes all the files and resources that go into creating an app. It provides editors for both your code and your user interfaces. Also, Xcode lets you build, run, and debug your app—providing simulators for iOS devices and a powerful integrated debugger.

The following areas are very useful:
* Navigator area. Provides quick access to the various parts of your project.
* Editor area. Allows you to edit source code, user interfaces, and other resources.
* Utility area. Provides information about selected items and access to ready-made resources. The Utility area is divided into two parts. The top is the inspector pane, where you view and edit information about items selected in the navigator or edit areas. The bottom is the library pane, where you access user interface elements, code snippets, and other resources.
* Toolbar. Used to build and run your apps, view the progress of running tasks, and configure your work environment.

![alt text](https://github.com/IrinaSTA/swiftcards/blob/master/Cards.xcassets/xcode.png)

## Running iOS Simulator
To build and run your Swift app, use the iOS Simulator app that’s included in Xcode. The simulator gives you an idea of how your app would look and behave if it were running on a device.

The simulator can model a number of different types of hardware—All the screen sizes and resolutions for both iPad and iPhone—so you can simulate your app on every device you’re developing for. In this lesson, use the iPhone 7 option.

**To run your app in the simulator:**

1. In the Scheme pop-up menu in the Xcode toolbar, choose iPhone 7.

![alt text](https://github.com/IrinaSTA/swiftcards/blob/master/Cards.xcassets/simulator.png)


The Scheme pop-up menu lets you choose which simulator or device you’d like to run your app on. Make sure you select the iPhone 7 Simulator, not an iOS device (you would use this if you want to hook up your own iPhone).

2. Click the Run button, located in the top-left corner of the Xcode toolbar.

After Xcode finishes building your project, the simulator starts automatically. It may take a few moments to start up the first time.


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

