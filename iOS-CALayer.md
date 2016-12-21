# CALayer

## Gradient Layer

```swift
class MyView: UIView {
    override func draw(_ rect: CGRect) {
        let gradientLayer = CAGradientLayer()

        gradientLayer.frame = layer.bounds
        gradientLayer.colors = [UIColor.red.cgColor, UIColor.green.cgColor, UIColor.yellow.cgColor]

        /**
         Defaults:
            start point x: 0.5, y: 0.0
            end point x: 0.5, y: 1.0

         Results in a vertical line segment, which the gradient always goes
         perpendicular to.

         Default gradient, therefore, goes from top to bottom.

         To achieve a left to right gradient, set the start and end points
         along a horizontal line, where the start point is to the left
         of the end point.
        */
        gradientLayer.startPoint = CGPoint(x: 0, y: 1)
        gradientLayer.endPoint = CGPoint(x: 1, y: 1)

        layer.addSublayer(gradientLayer)
    }
}
```

## Replicator Layer

### References

* Apple Developer
    * [CAReplicatorLayer](https://developer.apple.com/reference/quartzcore/careplicatorlayer)
* [CATransform3DMakeRotation Axis - O Reilly](https://books.google.com/books?id=fkXvibFJrpIC&pg=PA108&lpg=PA108&dq=catransform3dmakerotation+axis&source=bl&ots=kWuBUvKAn0&sig=ubpHwWle01XYjw8qPaIcTc7Zghs&hl=en&sa=X&ved=0ahUKEwii3frD7IXRAhUIyWMKHVJeDeoQ6AEIKDAC#v=onepage&q=catransform3dmakerotation%20axis&f=false)

## References
* [CALayer in Depth - CALayer.com](http://calayer.com/core-animation/2016/05/22/cashapelayer-in-depth.html)
* [CALayer 10 Examples - Ray Wenderlich](https://www.raywenderlich.com/90488/calayer-in-ios-with-swift-10-examples)
