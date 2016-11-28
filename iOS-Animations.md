# Animations

## Animated `UIImage`s

### References

* [Programming animated UIImageView](http://www.appcoda.com/ios-programming-animation-uiimageview/)

## Keyframe Animations

```swift
UIView.animateKeyframes(withDuration: 2, delay: 0, options: [.repeat, .autoreverse, .calculationModePaced], animations: {
        UIView.addKeyframe(withRelativeStartTime: 0, relativeDuration: 0) {
            spinner.transform = CGAffineTransform(rotationAngle: CGFloat(M_PI * 2)/3)
            spinner.backgroundColor = UIColor.blue
        }
        UIView.addKeyframe(withRelativeStartTime: 0, relativeDuration: 0) {
            spinner.transform = CGAffineTransform(rotationAngle: 2*CGFloat(M_PI * 2)/3)
            spinner.backgroundColor = UIColor.green
        }
        UIView.addKeyframe(withRelativeStartTime: 0, relativeDuration: 0) {
            spinner.transform = CGAffineTransform(rotationAngle: CGFloat(M_PI * 2))
            spinner.backgroundColor = UIColor.red
        }
    }, completion: nil)
```

### References
* [KeyFrame Animations - Mathew Sanders](http://mathewsanders.com/animations-in-swift-part-two/)


##
### References
* [KeyFrame Animations - Mathew Sanders](http://mathewsanders.com/animations-in-swift-part-two/)
* [Complex loading animation in Swift - Ray Wenderlich](https://www.raywenderlich.com/102590/how-to-create-a-complex-loading-animation-in-swift)

## Spring Damping

```swift
(void)animateWithDuration:(NSTimeInterval)duration
                  delay:(NSTimeInterval)delay
 usingSpringWithDamping:(CGFloat)dampingRatio
  initialSpringVelocity:(CGFloat)velocity
                options:(UIViewAnimationOptions)options
             animations:(void (^)(void))animations
             completion:(void (^)(BOOL finished))completion;
```

| parameter | description | values |
| --------- | ----------- | ------ |
| duration | How long the animation should take, in seconds. | if `<= 0`, no animation will be applied |
| dampingRatio | Amount of bouncing desired. | Use `1` to smoothly decelerate with no oscillation.  Values closer to `0` will increase oscillation/bouncing. The higher the value, the faster the oscillations will cease.|
| velocity | The spring's initial velocity. The damping ratio will proportionally decrement this value until the velocity reaches 0.| Higher values will increase the oscillations speed.|

### References
* Apple Developer
    * [animateWithDuration:usingSpringWithDamping](https://developer.apple.com/reference/uikit/uiview/1622594-animatewithduration?language=objc)
* [How to animate views with spring damping - Hacking with Swift](https://www.hackingwithswift.com/example-code/uikit/how-to-animate-views-with-spring-damping-using-animatewithduration)

## References
* [iOS Animation Tutorial](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwjpgYzmucHPAhUC5mMKHTuvARIQFggcMAA&url=https%3A%2F%2Fwww.raywenderlich.com%2F113674%2Fios-animation-tutorial-getting-started&usg=AFQjCNECnZZGDO4AIkDf0kw-MLc-WyHNGg&bvm=bv.134495766,d.cGc)
* [Animations Explained - Obj C IO](https://www.objc.io/issues/12-animations/animations-explained/)
* [Intro to CA Layers - Ray Wenderlich](https://www.raywenderlich.com/2502/calayers-tutorial-for-ios-introduction-to-calayers-tutorial)
