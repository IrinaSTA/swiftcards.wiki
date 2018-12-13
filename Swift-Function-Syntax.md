# Function Syntax

## Parameters

* Function can take, 0 or many parameters.
* Specify parameter with its name and type, e.g:

```
func someFunction(param1: String, param2: Int)
```

* By default parameters are named, and you must specify the name when calling the function:

```
let a = someFunction(param1: "hello", param2: 5)
```

* If you want the parameter name used when calling the function to be different to the one used to refer to the variable in the function definition, specify both:

```
func greet(person: String, from hometown: String) -> String {
    return "Hello \(person)!  Glad you could visit from \(hometown)."
}
print(greet(person: "Bill", from: "Cupertino"))
```

* If you don't want to specify the parameter name when the function is called, define the function with an argument label of `_` for that parameter:

```
func someFunction(_ firstParameterName: Int, secondParameterName: Int) {
    // In the function body, firstParameterName and secondParameterName
    // refer to the argument values for the first and second parameters.
}
someFunction(1, secondParameterName: 2)
```

## Return values
* Function can have 0, 1, or multiple return values.
* Specify return value in function definition after parameters list, with `->` and the type of the return value.

Read More:

https://docs.swift.org/swift-book/LanguageGuide/Functions.html