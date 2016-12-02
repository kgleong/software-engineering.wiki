# Drawing in iOS

## Paths, Strokes, and Fills

The code below draws a circle with a vertical line down the center.

```swift
import UIKit

@IBDesignable

class PushButtonView: UIButton {
    override func draw(_ rect: CGRect) {
        // Circle
        let path = UIBezierPath(ovalIn: rect)
        UIColor.red.setFill()
        path.fill()

        // Vertical Line
        let linePath = UIBezierPath()
        let lineLength = bounds.width * 0.8

        // Position cursor at a CGPoint
        linePath.move(to: CGPoint(x: bounds.width/2.0, y: bounds.height/2.0 - lineLength/2.0))

        // Draw line to a CGPoint
        linePath.addLine(to: CGPoint(x: bounds.width/2.0, y: bounds.height/2.0 + lineLength/2.0))

        // Configure stroke and draw
        linePath.lineWidth = 3.0
        UIColor.white.setStroke()
        linePath.stroke()
    }
}
```

## Frame vs Alignment Rectangles

### References

* [Difference between Frame and Alignment Rectangle - Stack Overflow](http://stackoverflow.com/questions/28152533/difference-between-frame-rectangle-and-alignment-rectangle)

## Layers

### References

* Apple Developer
    *[Layer](https://developer.apple.com/reference/uikit/uiview/1622436-layer)
* [UIView vs CALayer - Stack Overflow](http://stackoverflow.com/questions/7826306/what-are-the-differences-between-a-uiview-and-a-calayer)
* [Views vs Layers - Rapture in Venice](https://raptureinvenice.com/ios-brownbag-view-vs-layers-including-clock-demo/)

## References

* Apple developer
    * [Graphics and drawing overview](https://developer.apple.com/library/content/documentation/2DDrawing/Conceptual/DrawingPrintingiOS/GraphicsDrawingOverview/GraphicsDrawingOverview.html)
* [Core Graphics With Swift Tutorial - Ray Wenderlich](https://www.raywenderlich.com/90690/modern-core-graphics-with-swift-part-1)
* [Core Graphics Tutorial - Techopedia](http://www.techotopia.com/index.php/An_iOS_7_Graphics_Tutorial_using_Core_Graphics_and_Core_Image)
