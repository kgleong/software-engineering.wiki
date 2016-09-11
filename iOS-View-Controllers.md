# View Controllers

## Changing the root view controller

```swift
// in AppDelegate#didFinishLaunchingWithOptions
self.window = UIWindow(frame: UIScreen.mainScreen().bounds)

let tabBarViewController = UITabBarController()

if let window = self.window {
    window.rootViewController = tabBarViewController
    window.makeKeyAndVisible()
}
```

## TabBarViewController

## References
* Apple Developer
    * [View Controllers](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/)
