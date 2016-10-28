# Auto Layout

* [Keyboard Shortcuts](#keyboard-shortcuts)
* [Creating Views Programatically with AutoLayout](#Creating-Views-Programatically-with-AutoLayout)
* [Constraints](#constraints)
* [Layout guides](#layout-guides)
* [Layout anchors](#layout-anchors)
* [Content size](#content-size)
* [Top and Bottom Layout Guides](#top-and-bottom-layout-guides)
* [Compression resistance](#compression-resistance)
* [Content hugging](#content-hugging)
* [Notifications](#notifications)
* [Stack views](#stack-views)

## Keyboard Shortcuts

* `ALT+CMD+=` - aligns frames in interface builder that are misaligned according to their IB constraints.

## Creating Views Programatically with AutoLayout

### References
* [Learn to Love Auto Layout Programatically - Think and build it](http://www.thinkandbuild.it/learn-to-love-auto-layout-programmatically/)

## Constraints

### Setting up constraints

* Constraints should be set up in `loadView` or `viewDidLoad`.  Use `viewDidLoad` if constraints neeed to be added after dynamic content has been laid out.
* `updateConstraints()` - `UIView` method primarily used to batch update the contraints for multiple views.  Overriding this method is rarely done.

### References
* [Fixed width or height constraint - Happy Team Labs](https://happyteamlabs.com/blog/ios-fixed-height-width-constraint-autolayout/)

## Layout Guides

In iOS 9, layout guides were introduced to replace spacer or dummy views.

### References

* [Goodbye Spacer Views Hello Layout Guides - Use your loaf](http://useyourloaf.com/blog/goodbye-spacer-views-hello-layout-guides/)

## Layout Anchors

### References
* [Layout Anchors - Use your loaf](http://useyourloaf.com/blog/pain-free-constraints-with-layout-anchors/)

## Content Size

### References
* [Content Sizing Priorities](http://krakendev.io/blog/autolayout-magic-like-harry-potter-but-real)

## Top and Bottom Layout Guides

The *bottom layout guide* refers to the bottom of the view.

For example, if a view is sitting on top of a tab bar, then the *bottom layout guide* will reference the top of the tab bar.

## Compression Resistance

## Content Hugging

## Notifications

### KeyboardWillShowNotification

```swift
import UIKit

class ViewController: UIViewController {
    @IBOutlet weak var bottomConstraint: NSLayoutConstraint!
    @IBOutlet weak var textField: UITextField!

    override func viewDidLoad() {
        super.viewDidLoad()

        /*
            Register an observer with the `UIKeyboardWillShowNotification`
            event that will call the specified method when the event occurs.
        */
        NSNotificationCenter
            .defaultCenter()
            .addObserver(
                self,
                selector: #selector(ViewController.keyboardWillAppear(_:)),
                name: UIKeyboardWillShowNotification,
                // Allows filtering of notifications by sender.  If
                // `object` is specified, only notifications sent by that
                // object are handled.
                object: nil
            )
    }

    /*
        Adjust the text field so it sits above the keyboard.
    */
    func keyboardWillAppear(notification: NSNotification) {
        /*
            `userInfo` is a dictionary containing information that the notification passes
            to its observers.

            `UIKeyboardFrameEndUserInfoKey` is the frame of the keyboard after the animation
            that shows the keyboard ends.

            The `CGRect` is wrapped in an `NSValue` object, which allows C structs (e.g.,
            `CGRect`, `CGPoint`, `CGSize`, etc.) to be stored in collections (e.g., arrays,
            dictionaries, etc.)

            To unwrap an `NSValue` object, call the method corresponding to the expected type.
            E.g., if a `CGRect` is expected, call `CGRectValue`
        */
        let heightToAdd = (notification.userInfo![UIKeyboardFrameEndUserInfoKey]! as! NSValue)
                              .CGRectValue().size.height

        self.bottomConstraint.constant += heightToAdd
    }

    deinit {
        /*
            Unsubscribe from all notifications to avoid attempted accesses
            to deallocated objects.
        */
        NSNotificationCenter.defaultCenter().removeObserver(self)
    }
}
```

### References
* Apple Developer
    * [userInfo](https://developer.apple.com/reference/foundation/nsnotification/1409222-userinfo)
* [Object param in addObserver - StackOverflow](http://stackoverflow.com/questions/11643866/what-is-param-for-object-nsnotification-addobserver)
* [UIKeyboardFrameEndUserInfoKey vs UIKeyboardFrameBeginUserInfoKey - Stack Overflow](http://stackoverflow.com/questions/3332364/uikeyboardframebeginuserinfokey-uikeyboardframeenduserinfokey)
* [Storing CGRect in collections using NSValue - iOS Developer Tips](http://iosdevelopertips.com/cocoa/storing-cgpoint-cgsize-and-cgrect-in-collections-using-nsvalue.html)

## Stack Views

Stack views have the following attributes:

* **axis** - specifies the layout of the stack view, which can be either vertical or horizontal.
* **alignment** - specifies how subviews are aligned within the stack view.
* **distribution** - specifies how subview size and position will be determined.
* **spacing** - numerical value that specifies the spacing in points between subviews.

|Attribute Name|Value|Description|
|--------------|-----|-----------|
|alignment| Fill | For the dimension that the stack view isn't managing, subviews will fill it completely.  E.g., for a vertical stack view, the subviews will fill the entire width.|
|alignment| Top, Center, Bottom (Horizontal) or Leading, Center, Trailing (Vertical) | |
|alignment| [First \| Last] Baseline | Aligns the specified baseline for all subviews.  For multiline text, this aligns either the first or last lines.|
|distribution| Equal Centering| Request that the centers of each subview are equally spaced.|
|distribution| Equal Spacing | All subviews will be equally spaced apart, but will not be resized |
|distribution| Fill | One of the subviews is given priority based on the *content hugging properties* of all subviews. This subview is allotted most of the space, while the remaining subviews retain their defined sizes. |
|distribution| Fill Evenly | All subviews will be sized to take up an equal amount of space.  All of the stack view's space will be used.|
|distribution| Fill Proportionally| Uses up all the space in the stack view, but keeps subview sizes proportionally equal to each other.  For example, if one view is twice as large as another, the stack view will keep that proportion when scaling|


### References
* [Stack Views - App Coda](http://www.appcoda.com/learnswift/stack-views.html)
* [UIStackView Distribution Types - Hacking With Swift](https://www.hackingwithswift.com/example-code/uikit/what-are-the-different-uistackview-distribution-types)
* [UIStackView Demystified - Raizlabs](https://www.raizlabs.com/dev/2016/04/uistackview/)


## References
* Apple Developer
    * [Understanding Auto Layout](https://developer.apple.com/library/content/documentation/UserExperience/Conceptual/AutolayoutPG/)
* [Frame vs Bounds vs Origin - StackOverflow](http://stackoverflow.com/questions/1071112/uiviews-frame-bounds-center-origin-when-to-use-what)
* [Auto Layout Intro - App Coda](http://www.appcoda.com/learnswift/auto-layout-intro.html)
