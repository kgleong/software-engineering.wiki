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

#### What does as [[String AnyObject]] for?

#### What does as? <Type> do?

### iOS Framework Questions

#### Whats an IBOutlet?

