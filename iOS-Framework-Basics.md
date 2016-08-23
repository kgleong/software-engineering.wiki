# iOS Framework Basics

## Questions

### Swift Questions

#### What does !! do?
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

#### What is `as [[String: AnyObject]]` for?
This is an array of dictionaries.

Each dictionary contains `String` keys that map to `AnyObject` values.

#### What does as? and as! <Type> do?

#### Forced Downcast

`as!` is a forced downcast, used when the downcast is expected to succeed.

This will downcast and force unwrap.

If the downcast returns a `nil` value a runtime error will occur.

#### Conditional Downcast

`as?` is a conditional downcast, which allows subsequent checks to see if a downcast was successful.

### iOS Framework Questions

#### Whats an IBOutlet?

