# Images

## Image Sizes

Prepare three different resolutions for each image to support different screen sizes:

|Suffix|Target Devices|
|------|--------------|
|none| Non-retina devices, such as the iPad 2|
|2x| iPhone 4-7(s)|
|3x| iPhone 6-7 Plus|

Image files should follow this naming convention:

```
image.png
image@2x.png
image@3x.png
```

This naming convention allows Xcode to automatically assign them to the correct device resolution when dragged and dropped into the assets folder.

## References
* Apple Developer
    * [iOS Custom Icon Guidelines](https://developer.apple.com/ios/human-interface-guidelines/graphics/custom-icons/)
