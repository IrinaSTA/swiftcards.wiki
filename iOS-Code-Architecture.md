## MVC

* Can do MVC in Swift - apple has a particular way of doing it 
* Apparently it's not so great because the view controller becomes massive, and so tightly coupled to the view that it's very hard to unit test.
* But maybe still the best option if we're only making something simple.

## MVVM

* Model-View-ViewModel
* Model holds just information/data: not responsible for much business logic.
* View handles data presentation, in a slightly more active way than standard MVC.
  * Contains behaviours, events, data-bindings
  * View handles its own events
  * NOT responsible for maintaining its state - syncs with viewmodel.
* ViewModel
  * Presentation separation: keeps nuances of view separate from model.
  * Passes things from model to view and back.
  * 



Learn more:

https://medium.com/ios-os-x-development/ios-architecture-patterns-ecba4c38de52
