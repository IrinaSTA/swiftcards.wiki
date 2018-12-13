* Extensions add new functionality to an existing class (or struct, enum, etc), including a class you didn't write.

Extensions can:
* Add computed instance properties and type properties
* Define instance methods and type methods
* Provide new initializers
* Make an existing type conform to a protocol - **I think this is particularly common**

## Syntax

* To add an extension to a type (i.e. class etc) to make it conform to one or more protocols, do this:

```
extension SomeType: SomeProtocol, AnotherProtocol {
    // implementation of protocol requirements goes here
}
```


Further reading:

https://docs.swift.org/swift-book/LanguageGuide/Extensions.html