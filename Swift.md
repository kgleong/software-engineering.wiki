# Swift

## General References
* [Understanding Swift - Codepath](https://guides.codepath.com/ios/Understanding-Swift)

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
    * Internal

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
