# `UITabBar`
* [Creating a UITabBarController programatically](#Creating-a-UITabBarController-programatically)

## Customizing `UITabBar`

### References
* [Tab bar custom color - StackOverflow](http://stackoverflow.com/questions/30041127/ios-8-tab-bar-item-background-colour)
* [Customize tab bar background - AppCoda](http://www.appcoda.com/ios-programming-how-to-customize-tab-bar-background-appearance/)

## Creating a UITabBarController programatically

In `AppDelegate`, instantiate the custom tab bar controller:

```swift
func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
    self.window = UIWindow(frame: UIScreen.mainScreen().bounds)

    if let window = self.window {
        window.rootViewController = MyTabBarController()
        window.makeKeyAndVisible()
    }

    return true
}
```

In `MyTabBarController`, the following shows how to incorporate a `UINavigationController` with a `UITabBarController` programatically.

```swift
import UIKit

class MyTabBarController: UITabBarController {
    override func viewDidLoad() {
        super.viewDidLoad()

        setupView()
    }

    // MARK: - View Setup

    func setupView() {
        // Create separate navigation controllers for each tab
        let navigationControllerOne = createNavigationController()
        let navigationControllerTwo = createNavigationController()

        // Add both view controllers to the tab bar controller.
        viewControllers = [navigationControllerOne, navigationControllerTwo]

        // Set the title and image for each individual `UITabBarItem`
        navigationControllerOne.title = "First Screen"
        navigationControllerOne.tabBarItem.image = UIImage(named: "first-screen-icon")

        navigationControllerTwo.title = "First Screen"
        navigationControllerOne.tabBarItem.image = UIImage(named: "second-screen-icon")
    }

    # Use a storyboard generated navigation controller
    func createNavigationController() -> MovieListNavigationController {
        let storyboard = UIStoryboard(name: "Main", bundle: nil)

        return storyboard
            .instantiateViewControllerWithIdentifier(
                "com.example.MyNavigationController"
            ) as! UINavigationController
    }
}
```

### References
* [How to create a tab bar programatically - Varun Murali](http://www.varunmurali.com/tab-bar-tutorial.html)

## References
* Apple Developer
    * [UITabBar](https://developer.apple.com/library/content/documentation/UserExperience/Conceptual/UIKitUICatalog/UITabBar.html)
