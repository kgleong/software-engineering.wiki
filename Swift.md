# Swift

## General References
* Apple Developer Resources
    * [Swift Language Guide - Apple Developer](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/TheBasics.html)
    * [Swift Standard Library Reference - Apple Developer](https://developer.apple.com/library/mac/documentation/General/Reference/SwiftStandardLibraryReference/index.html)
* [Understanding Swift - Codepath](https://guides.codepath.com/ios/Understanding-Swift)

## Basics

### Constants and Variables
```swift
let defaultName = "John Doe"
var name = "Abraham Lincoln"

# Sigle line assignment of multiple variables:
let defaultFirstName = "John", defaultLastName = "Doe"
let name = "Abraham", lastName = "Lincoln"
```
* Constants are defined using `let`.
* Variables that can change are declared with `var`.

### Types
* Can be explicitly provided via `:<Type>`.  E.g., `let name: String = "Abraham Lincoln"`
* Without an explicit type, the compiler will choose a type based on the value given at definition.
* Type Aliases
    * Types can be aliased for increased readability.
```swift
typealias eightBit = UInt8

print(eightBit.max)

// prints 255
```

## Tuples

## Optionals
* Optional types allow variables to be either `nil` or a value of specified type.
```swift
var intFromString = Int("foo") // returns nil
```
* `intFromString` is of type `Int?`, since a failed integer conversion returns `nil`

### Testing existence of optional variables
```swift
var answer:String? // Automatically set to nil
answer = "The Hudson River"

if answer != nil {
  print(answer) // prints Optional("The Hudson River")

  // Forced unwrapping using '!'
  print(answer!) // prints "The Hudson River"
}
```

### Nil coalescing operator ??
```swift
var foo:Int?

print(foo ?? 6)
// prints 6
```
* `foo ?? 6` is the equivalent of `foo == nil ? foo! : 6`

## Collections

### Arrays
```swift
// The following all produce the same end array:
var scores: [Double] = [10.0, 9.98]
var scores = [10.0, 9.98]
var scores = [Double](); scores.append(10.0); scores.append(9.98)
var scores = [Double](); scores += [10.0, 9.98]

// Returns a boolean
scores.isEmpty

// Initialize an array with default values
print([Double](count: 3, repeatedValue: 0.0) // prints [0.0, 0.0, 0.0]

```

### Sets
* Unordered collection containing unique values.

```swift
// The following all produce the same set
var groceryList: Set<String> = Set<String>(); groceryList.insert("popcorn")
var groceryList: Set<String> = ["popcorn"]

groceryList.contains("popcorn") // returns a Boolean
groceryList.remove("popcorn") // returns "popcorn" or nil if not found
```
* Elements inserted into sets must conform to the `Hashable` and `Equitable` protocols

#### Set operations
```swift
var myGroceryList: Set<String> = ["apples", "oranges"]
var spouseGroceryList: Set<String> = ["apples", "bananas"]

myGroceryList.intersect(spouseGroceryList) // ["apples"]
myGroceryList.union(spouseGroceryList) // ["oranges", "bananas", "apples"]
myGroceryList.subtract(spouseGroceryList) // ["oranges"]
myGroceryList.exclusiveOr(spouseGroceryList) // ["oranges", "bananas"]
```

## Functions
```swift
func getDirections(from: pointA: String to: pointB: String) -> [String] {
    return = [
        "start at \(pointA)",
        "finish at \(pointB)",
    ]
}

// The first parameter name is never used in a function call.
getDirections("SFO", to:"Los Angeles")
```
* Parameters
    * External
        * `from` and `to` are external parameter names.
    * Internal
        * `pointA` and `pointB` are internal parameter names.

```swift
/*
    Using '_' for external parameter names will exclude them
    from being required by clients when invoking.

    Function signature: getDirections(_:_:)

*/
func getDirections(_ pointA: String _ pointB: String) { ... }

getDirections("SFO", "Los Angeles")
```

### References
* [What is _: in Swift Telling me? - Stack Overflow](http://stackoverflow.com/questions/30876068/what-is-in-swift-telling-me)

## Closures
* Closures have the following basic structure:
```swift
{ (<parameters>) -> <return type> in
    <statements>
}
```
* Parts of a closure
    * `in` keyword signals the end of the parameter and return type declarations and the beginning of the function body.

### References
* [Closures - Apple Developers](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/Closures.html)

## Mirror
```swift
let someSet: Set<String> = ["apple", "orange"]

Mirror(reflecting: someSet).subjectType // Set<String>

// Do something if the object is a Set.
if Mirror(reflecting: someSet).subjectType == Set<String>.self {
    ...
}
```

### References
* [Mirror - Apple Developer](https://developer.apple.com/library/ios/documentation/Swift/Reference/Swift_Mirror_Structure/index.html)

