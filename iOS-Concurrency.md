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

## References
* Apple Developers
    * [UIApplicationDelegate](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIApplicationDelegate_Protocol/index.html)
    * [Background execution](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/BackgroundExecution/BackgroundExecution.html)
* [applicationWillEnterForeground vs applicationDidBecomeActive - Stack Overflow](http://stackoverflow.com/questions/3712979/applicationwillenterforeground-vs-applicationdidbecomeactive-applicationwillre)
* [Multithreading in iOS - Codepath](https://guides.codepath.com/ios/Multithreading-in-iOS)
