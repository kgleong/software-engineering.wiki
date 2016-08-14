# Swift

## General References
* [Understanding Swift - Codepath](https://guides.codepath.com/ios/Understanding-Swift)
* [Swift Language Guide - Apple Developer](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/TheBasics.html)

## Basics

### Constants and Variables
```
let defaultName = "John Doe"
var name = "Abraham Lincoln"

# Multi-line assignment:
let defaultFirstName = "John", defaultLastName = "Doe"
let name = "Abraham", lastName = "Lincoln"
```
* Constants are defined using `let`.
* Variables that can change are declared with `var`.

### Types
* Can be explicitly provided via `:<Type>`.  E.g., `let name:String = "Abraham Lincoln"`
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

## Functions
```swift
func getDirections(from: pointA:String to: pointB:String) -> [String] {
    return = [
        "start at \(pointA)",
        "finish at \(pointB)",
    ]
}

// Example usage
getDirections("SFO", to:"Los Angeles")
```
* Parameters
    * External
        * `from` and `to` are external parameter names.
    * Internal
        * `pointA` and `pointB` are internal parameter names.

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

## Question Mark and Exclamation Point
