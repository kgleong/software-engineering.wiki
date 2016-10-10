# `UIView`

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
