## Protocols

* A protocol defines a blueprint of methods, properties and other requirements related to some piece of functionality.
* To **adopt** this protocol, a class mentions it in its class definition, and must include all the methods and variables named in the protocol definition:

```
```

## Delegates

* A **delegate** is an object that acts on behalf of, or in coordination with, another object.
* e.g. a text field's delegate knows when important events occur in its text field (e.g. user starts or stops typing), and can use this info to save data, clear data, dismiss keyboard, etc.

## What can serve as a delegate?

* Any object can be another object's delegate if it conforms to the relevant **protocol** (e.g. the UITextFieldDelegate protocol)
* Quite common to make a view controller the delegate for any objects it manages, by having it **adopt** the relevant protocols
  * To adopt a protocol, just add it in the class declaration line: e.g. `class ViewController: UIViewController, UITextFieldDelegate {`
  * Can then set the viewcontroller as a delegate by writing `nameTextField.delegate = self` in the `viewDidLoad()` function
* Different delegate protocols give an object access to different sets of methods.