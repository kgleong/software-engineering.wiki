# Notifications in iOS

## Unsubscribing

```swift
deinit {
    /*
        Unsubscribe from all notifications to avoid attempted accesses
        to deallocated objects.
    */
    NSNotificationCenter.defaultCenter().removeObserver(self)
}
```
