# Optionals

* An Optional is a type in Swift. It represents either a wrapped value (e.g. a String, Int, etc.) which must be unwrapped, or nil (i.e. the absence of a value).

* Optionals are returned by various operations: e.g. accessing a dictionary value using a key, or an array's index using an element.

* Can declare an optional like so:

```
let shortForm: Int? = Int("42")
let longForm: Optional<Int> = Int("42")
```

## Unwrapping

* To use an Optional like a string (or int, etc), you must unwrap it through one of several methods.

### Optional binding

```
if let starPath = imagePaths["star"] {
    print("The star image is at '\(starPath)'")
} else {
    print("Couldn't find the star image")
}
```

### Optional chaining

```
if imagePaths["star"]?.hasSuffix(".png") == true {
    print("The star image is in PNG format")
}
```

* The `?` is an optional chaining operator. If the optional is nil, the condition will be false.

### The Nil-Coalescing Operator

* Assign a variable to either the optional, or some default value if the former is nil.

```
let defaultImagePath = "/images/default.png"
let heartPath = imagePaths["heart"] ?? defaultImagePath
print(heartPath)
```

* Can chain the ?? operators together with further optionals as long as there is some non-optional default on the right.

### Unconditional Unwrapping

* If you're certain that the optional contains a value, you can add ! on the end to force unwrap. This will trigger a runtime error if the optional is nil.

```
let number = Int("42")!
print(number)
```