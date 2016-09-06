# iOS Framework Basics

* [App Life Cycle](#app-life-cycle)
* [AppDelegate.swift](#app-delegate)

## App Life Cycle

An application will always be in one of the following states:

| State | Description |
| --- | --- |
| **Not running** | The app has not been launched, or was launched but terminated by the system. |
| **Inactive** | The app is in the foreground, not receiving events, but may be executing code.  Apps normally will enter this state as it transitions to or from the *Active* state. |
| **Active** | The app is in the foreground, and able to receive events and execute code. |
| **Background** | The app is in the background, and able to execute code. Apps will transition to this state before entering the *Suspended* state.  Apps may request for more time in the *Background* state from the operating system if needed.|
| **Suspended** | The app is in the background and not executing code. The app is still in memory, but unable to perform any instructions.  The operating system will not send any notifications to the app when transitioning an app to this state.  Any suspended apps are prime candidates to be purged from memory in favor of foreground apps if memory is low.|

[[https://github.com/kgleong/software-engineering/blob/master/images/ios_app_life_cycle.png|alt=iOS app life cycle]]

### References
* Apple Developer
    * [The app life cyle](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/TheAppLifeCycle/TheAppLifeCycle.html)

## App Delegate

The `AppDelegate` is where behavior can be customized at the application level.

There are numerous lifecycle callbacks that can be customized in the `AppDelegate.swift` file:

```swift
    func application(
        application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?
        ) -> Bool {

        // Add any tasks here that should be performed once the application
        // has launched.
        return true
    }

    func applicationWillResignActive(application: UIApplication) {
        // This method will run when the application is interrupted.
        // E.g., there is an incoming phone call/SMS message, or the user
        // quits the application or switches to another application.

        // For games, this is a good place to pause gameplay.
    }

    func applicationDidEnterBackground(application: UIApplication) {
        // Use this method to release shared resources, save user data, invalidate timers, and store enough application state information to restore your application to its current state in case it is terminated later.
        // If your application supports background execution, this method is called instead of applicationWillTerminate: when the user quits.
    }

    func applicationWillTerminate(application: UIApplication) {
        // Called when the application is about to terminate. Save data if appropriate. See also applicationDidEnterBackground:.
    }

    func applicationWillEnterForeground(application: UIApplication) {
        // Called as part of the transition from the background to the inactive state; here you can undo many of the changes made on entering the background.
    }

    func applicationDidBecomeActive(application: UIApplication) {
        // Restart any tasks that were paused (or not yet started) while the application was inactive. If the application was previously in the background, optionally refresh the user interface.
    }

```

## View Controllers

## Storyboards

## Questions

### What is an IBOutlet?

### What is a segue?

## Table Views

### References
* [Custom header - iOS creator](http://www.ioscreator.com/tutorials/customizing-header-footer-table-view-ios8-swift)

