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
// The following produce the same array:
var scores: [Double] = [10.0, 9.98]
var scores = [10.0, 9.98]
var scores = [Double](); scores.append(10.0); scores.append(9.98)
var scores = [Double](); scores += [10.0, 9.98]

scores.isEmpty // false

// Initialize an array with default values
print([Double](count: 3, repeatedValue: 0.0) // prints [0.0, 0.0, 0.0]
```

### Sets
* Unordered collection containing unique values.

```swift
// The following produce the same set:
var groceryList: Set<String> = Set<String>(); groceryList.insert("popcorn")
var groceryList: Set<String> = ["popcorn"]

groceryList.contains("popcorn") // true
groceryList.remove("popcorn") // returns "popcorn" (or nil if not found)
```
* Elements inserted into sets must conform to the `Hashable` and `Equatable` protocols

#### Set operations
```swift
var myGroceryList: Set<String> = ["apples", "oranges"]
var spouseGroceryList: Set<String> = ["apples", "bananas"]

myGroceryList.intersect(spouseGroceryList) // ["apples"]
myGroceryList.union(spouseGroceryList) // ["oranges", "bananas", "apples"]
myGroceryList.subtract(spouseGroceryList) // ["oranges"]
myGroceryList.exclusiveOr(spouseGroceryList) // ["oranges", "bananas"]

myGroceryList.isSubsetOf(spouseGroceryList) // false
myGroceryList.isSupersetOf(spouseGroceryList) // false
myGroceryList.isDisjointWith(["pears"]) // true
```

## Dictionaries
* Unordered key value pairs.

```swift
// The following produce the same dictionary:
var reportCard: Dictionary<String, Double> = ["math": 5.0, "english": 4.0]
var reportCard: [String:Double] = ["math": 5.0, "english": 4.0]
var reportCard = ["math": 5.0, "english": 4.0]

var reportCard = [String:Double](); reportCard["math"] = 5.0; reportCard["english"] = 4.0

// Returning the previous value
reportCard.updateValue(5.5, forKey: "math") // returns 5.0 (or nil if no previous value was found)
reportCard.removeValueForKey("math") // returns 5.5 (or nil if no value existed)

// Iterating
for(subject, score) in reportCard {
    print("Grade for \(subject) was: \(score)")
}

/* Output
    Grade for math was: 5.5
    Grade for english was: 4.0
*/

// Iterating over keys OR values only
for score in reportCard.values { print(score) } // 5.5, 4.0
for subject in reportCard.keys { print(subject) } // "math", "english"

// Creating an array from a dictionary's keys/values
[String](reportCard.keys) // ["math", "english"]
[String](reportCard.keys.sort) // ["english", "math"]
```

## Hashable and Equatable Protocols
```swift
// == must be defined in the global scope
// Swift defines
func ==(lhs: Person, rhs: Person) -> Bool {
    return (lhs.firstName + lhs.lastName) == (rhs.firstName + rhs.lastName)
}

class Person : Hashable {
    var lastName:String
    var firstName:String

    init(firstName: String, lastName: String) {
        self.firstName = firstName
        self.lastName = lastName
    }

    // Hashable protocol requires a `hashValue` instance variable
    var hashValue: Int {
        return (firstName + lastName).hashValue
    }
}

// Person can now be added to collections that require a Hashable object.
// E.g., Set, Dictionary.
var personSet:Set<Person> =  [
    Person(firstName: "Abraham", lastName: "Lincoln"),
    Person(firstName: "Barack", lastName: "Obama"),
    Person(firstName: "Abraham", lastName: "Lincoln"),
]

personSet.count // 2
```

## Functions
Every function has a *type*, which is made up of the function's:
* parameter types
* return type

This allows a function to be:
* passed as paramters to other functions
* returned by other functions

### Parameters
```swift
func addNumbers(firstNumber: Int, secondNumber: Int) -> Int {
    return firstNumber + secondNumber
}

// First parameter name is always left out.
addNumbers(5, secondNumber: 6)
```

```swift
// Function signature: getDirections(from:to:)
func getDirections(from pointA: String, to pointB: String) -> [String] {
    return [
        "start at \(pointA)",
        "finish at \(pointB)",
    ]
}

// When specifying external param names, they must be used in the method call.
getDirections(from: "SFO", to:"Los Angeles")
```
* Parameters
    * External
        * `from` and `to` are external parameter names.
    * Local
        * `pointA` and `pointB` are local parameter names.
* `->` is called the *return arrow* and indicates the return type

```swift
/*
    Using '_' for external parameter names will exclude them
    from being required by clients when invoking.

    Function signature: getDirections(_:_:)
*/
func getDirections(pointA: String _ pointB: String) { ... }

getDirections("SFO", "Los Angeles")
```

```swift
// Default parameters should be listed last.
func sayHello(name: String, greeting: String = "Hello") {
    print("\(greeting) \(name)")
}

sayHello("Jim")
```

### Returning tuples (multiple return values)

### References
* [What is _: in Swift Telling me? - Stack Overflow](http://stackoverflow.com/questions/30876068/what-is-in-swift-telling-me)

## Closures
* Closures have the following basic structure:
```swift
{
    (<parameters>) -> <return type> in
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

