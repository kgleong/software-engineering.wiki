# `UIImageView`

## Circular Images

```swift
class MyCell: UITableViewCell {
    @IBOutlet weak var myImage: UIImageView!

    override func awakeFromNib() {
        super.awakeFromNib()

        // Circular avatar image
        myImage.layer.cornerRadius = myImage.frame.width / 2
        myImage.clipsToBounds = true

        // Image border
        myImage.layer.borderWidth = 3.0
        myImage.layer.borderColor = UIColor.darkGray.cgColor
    }
}
```

### References
* [Circular Image CALayer - App Coda](https://www.appcoda.com/ios-programming-circular-image-calayer/)
