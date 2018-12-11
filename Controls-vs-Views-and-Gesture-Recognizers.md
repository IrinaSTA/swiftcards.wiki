* A **control** (UIControl) is a subclass of UIView that is specialised to respond to user actions in some specific way.
  * e.g. a button
  * NB: a control is NOT the same a a controller.
* Can give a view the same capabilities as a control by adding a **gesture recognizer** object.
  * These interpret specific touch patterns (tap, swipe, pinch, rotation, etc.): can then write action that's called whenever these patterns happen.
  * Can drag these on top of a view (e.g. an image view) to connect those, then CTRL-drag into your code as usual to create an action.