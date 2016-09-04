# Concurrency
* [Grand Central Dispatch](#grand-central-dispatch)
* [Async Network Calls](#async-network-calls)

## Grand Central Dispatch

```swift
dispatch_async(
    dispatch_get_global_queue(QOS_CLASS_USER_INITIATED, 0)
) { print("Async Operation") }
```

* `dispatch_async`

* `dispatch_get_global_queue`
    * arg1: the queue to use. This is an `Int`.
    * arg2: always 0.  This is a placeholder that may be used in the future by Apple.

### References

* Apple Developer
    * [GCD Reference](https://developer.apple.com/library/ios/documentation/Performance/Reference/GCD_libdispatch_Ref/)
* [Grand Central Dispatch - Ray Wenderlich](https://www.raywenderlich.com/79149/grand-central-dispatch-tutorial-swift-part-1)
* [GCD 101 - Hacking With Swift](https://www.hackingwithswift.com/read/9/3/gcd-101-dispatch_async)

## Async Network calls

```swift

```

### Making an exception for App Transport Security (ATS)

### References
* Grok Swift
    * [Building URLs with NSURLComponents and NSURLQueryItems - Grok Swift](https://grokswift.com/building-urls/)
    * [Simple REST with Swift - Grok Swift](https://grokswift.com/simple-rest-with-swift/)
* [Network Programming - Codepath](https://guides.codepath.com/ios/Network-Programming)
* [NSURLSession - Ray Wenderlich](https://www.raywenderlich.com/110458/nsurlsession-tutorial-getting-started)
* [Making a network request in Swift - Treehouse](http://blog.teamtreehouse.com/making-network-request-swift)
* [How to make an HTTP call in Swift - Stack Overflow](http://stackoverflow.com/questions/24016142/how-to-make-an-http-request-in-swift)

