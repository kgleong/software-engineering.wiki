# `UIView`

## Positiong properties

**CGRect**
* A struct containing the following sub structs:
    * **Origin** - A `CGPoint` representing the top left corner of a frame or bounds.
    * **Size** - A `CGSize` struct representing the width and length.

**Frame**
Describes the minimal bounding box for the view with respect to the parent view's coordinate system.  This also takes into account any transformations (e.g., rotation, scaling) that have been applied.

This is a computed property.

Calculated using the `bounds`, `position`, and `transform`.

Changing the frame may also update these dependent properties as well.

According to Apple's documentation on the [frame property](https://developer.apple.com/reference/uikit/uiview/1622621-frame), be wary of the `view.frame` property when transforms are applied.

If transformations may be applied to a view, then it's better to reference the center and bounds when repositioning the view.

This is because the `frame` property is undefined after a non-identity transformation is applied.

**Bounds**


**Center**
A `CGPoint` that represents the center of view with respect to the parent's coordinate system.

### References

* [How to center a subview - StackOverflow](http://stackoverflow.com/questions/11251988/how-to-center-a-subview-of-uiview)
* [Understanding UIScrollView and Bounds - Oleb.net](https://oleb.net/blog/2014/04/understanding-uiscrollview/)
* [You Probably don't understand frames and bounds - Ash Furrow](https://ashfurrow.com/blog/you-probably-dont-understand-frames-and-bounds/)
* [Core Animation - Google books](https://books.google.com/books?id=OUFsAQAAQBAJ&pg=PT50&lpg=PT50&dq=frame+bounds+computed+property+ios&source=bl&ots=kSpy8wFN4B&sig=Z3XCjNvnkHK71v7ODlHAWGZevck&hl=en&sa=X&ved=0ahUKEwj6vuWm1L_RAhVLjFQKHSOKBZEQ6AEIPDAF#v=onepage&q=frame%20bounds%20computed%20property%20ios&f=false)
* [Whats the different between frame and bounds - StackOverflow](http://stackoverflow.com/questions/1210047/cocoa-whats-the-difference-between-the-frame-and-the-bounds)


## Initializers

### References

* [How do I write a custom init for a UIView - StackOverflow](http://stackoverflow.com/questions/24339145/how-do-i-write-a-custom-init-for-a-uiview-subclass-in-swift)

## Lifecyle

|Callback|Trigger|
|--------|-----------|
|`init(frame:)`||
|`init(coder:)`||
|`willMoveToSuperview`||
|`invalidateIntrinsicContentSize`||
|`didMoveToSuperview`|The view has been added to a view hierarchy.  `self.superview` is now populated.|
|`awakeFromNib`||
|`willMoveToWindow`||
|`needsUpdateConstraints`||
|`didMoveToWindow`||
|`layoutSubviews`||
|`drawRect`||

### References
* Apple Developer
    * [UIView](https://developer.apple.com/reference/uikit/uiview)
* [Lifecycle UIView](https://bradbambara.wordpress.com/2015/01/18/object-life-cycle-uiview/)
* [UIView - How to get notified when view is loaded - StackOverflow](http://stackoverflow.com/questions/4501974/uiview-how-to-get-notified-when-the-view-is-loaded)

## Custom Interface Builder `UIView`

### References
* [Building Custom Views with IBDesignable - Think and Build](http://www.thinkandbuild.it/building-custom-ui-element-with-ibdesignable/)

## Navigation Controller interactions

### Extending the view under the navigation bar

```swift
var viewController = UIViewController()

// The top of the view will be under the status bar the navigation bar,
// if present.
viewController.edgesForExtendedLayout = UIRectEdge.None

// The root view fills the entire screen, including under the status bar and
// under a navigation bar if present.
viewController.edgesForExtendedLayout = UIRectEdge.All
```

[All `UIRectEdge` values](https://developer.xamarin.com/api/type/UIKit.UIRectEdge/)

#### References

* [`edgesForExtendedLayout`-StackOverflow](http://stackoverflow.com/questions/18798792/explaining-difference-between-automaticallyadjustsscrollviewinsets-extendedlayo)

