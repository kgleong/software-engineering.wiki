# View Controllers
* [Changing the root view controller](#Changing-the-root-view-controller)
* [UITabBarController](#uitabbarcontroller)

## Changing the root view controller

```swift
// In AppDelegate.swift

/*
    `window` is an optional public property that the
    UIApplicationDelegate protocol defines.

    when the application instantiates the app delegate class,
    it looks for the app delegate's `window` property.

    if `nil`, it creates the window.
*/
var window: UIWindow?

func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
    // Remove the custom iOS target property: `Main storyboard file base name`
    // since the main storyboard is not being used to specify the app's entry point.
    let storyboard = UIStoryboard.init(name: "Main", bundle: nil)

    // Creates an instance of a controller that contains IBOutlets.
    // I.e., any controller that connects properties to object in a storyboard
    // or xib/nib file.
    let homeController =
        storyboard.instantiateViewControllerWithIdentifier(
            "homeController"
        ) as! HomeController

    /*
        A UIScreen contains properties associated with a display (hardware)
        An iOS device has one main screen and optional attached screens.

        `UIScreen#bounds` returns a `CGRect`, which describes the screen dimensions in points.
    */
    self.window = UIWindow(frame: UIScreen.mainScreen().bounds)

    if let window = self.window {
        window.rootViewController = homeController
        window.makeKeyAndVisible()
    }

    return true
}
```

### References
* Apple Developer
    * [UIScreen](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIScreen_Class/)
    * [UIWindow](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIWindow_Class/)
* [How is the main UIWindow Instantiated - StackOverflow](http://stackoverflow.com/questions/16445709/in-an-appdelegate-how-is-the-main-uiwindow-instantiated)
* [makeKeyAndVisible - StackOverflow](http://stackoverflow.com/questions/25260290/makekeywindow-vs-makekeyandvisible)

## UITabBarController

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
                "MyNavigationController"
            ) as! UINavigationController
    }
}
```

### References
* [How to create a tab bar programatically - Varun Murali](http://www.varunmurali.com/tab-bar-tutorial.html)

## References
* Apple Developer
    * [View Controllers](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/)
