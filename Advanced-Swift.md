# Advanced Swift

## Swift Questions

### What does !! do?
```swift
Alamofire.request(.GET, PhotosViewController.PHOTOS_URL)
    .responseJSON { response in
        var slugs = [String]()

        if let json = response.result.value {
            if let posts = json["response"]!!["posts"] as? [[String: AnyObject]] {
                for post in posts {
                    if let slug = post["slug"] as? String {
                        slugs.append(slug)
                    }
                }
            }
        }
        print(slugs)
}
```

### What's the difference between `Any` and `AnyObject`?

### What is `as [[String: AnyObject]]` for?
This is an array of dictionaries.

Each dictionary contains `String` keys that map to `AnyObject` values.

### What does as? and as! <Type> do?

#### Forced Downcast

```swift
var anyValue: Any = 5

// Use as! when the downcast should succeed.
// If it doesn't, a runtime error will occur.
print(anyValue as! Int + 11) // 16
```

`as!` is a forced downcast, used when the downcast is expected to succeed.

This will downcast and force unwrap.

If the downcast returns a `nil` value a runtime error will occur.

#### Conditional Downcast

`as?` is a conditional downcast, which allows subsequent checks to see if a downcast was successful.

```swift
var anyValue: Any = "not an Int"

// Use as? in order to handle downcast failures.
if var downcastedValue = anyValue as? Int {
    print("downcast of \(downcastedValue) successful")
}
else {
    print("value not an Int")
}

// prints "value not an Int"
```
