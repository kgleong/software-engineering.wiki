# Concurrency
* [Grand Central Dispatch](#grand-central-dispatch)
* [Async Network Calls](#async-network-calls)

## Grand Central Dispatch

```swift
dispatch_async(
    dispatch_get_global_queue(QOS_CLASS_USER_INITIATED, 0)
) { print("Async Operation") }
```

* `dispatch_async`

* `dispatch_get_global_queue`
    * arg1: the queue to use. This is an `Int`.
    * arg2: always 0.  This is a placeholder that may be used in the future by Apple.

### References

* Apple Developer
    * [GCD Reference](https://developer.apple.com/library/ios/documentation/Performance/Reference/GCD_libdispatch_Ref/)
* [Grand Central Dispatch - Ray Wenderlich](https://www.raywenderlich.com/79149/grand-central-dispatch-tutorial-swift-part-1)
* [GCD 101 - Hacking With Swift](https://www.hackingwithswift.com/read/9/3/gcd-101-dispatch_async)

## Async Network calls

### Making the network call

```swift
class func getMovies(path: String, onComplete: (NSData?, NSURLResponse?, NSError?) -> Void) {
        let url = createUrl("\(moviesPath)\(path)")!
        print("\(url)")

        let session = NSURLSession(configuration: NSURLSessionConfiguration.defaultSessionConfiguration())
        let task = session.dataTaskWithRequest(NSURLRequest(URL: url), completionHandler: onComplete)
        task.resume()
    }

    private class func createUrl(path: String) -> NSURL? {
        let urlComponent = NSURLComponents()

        urlComponent.scheme = scheme
        urlComponent.host = host
        urlComponent.path = path
        urlComponent.queryItems = [apiKeyQueryParam()]

        return urlComponent.URL
    }

    private class func apiKeyQueryParam() -> NSURLQueryItem {
        return NSURLQueryItem(name: apiKeyParam, value: apiKey)
    }
```

### After network call completes

```swift
func onNowPlayingComplete(data: NSData?, response: NSURLResponse?, error: NSError?) {
        // Print out response information
        if let httpResponse = response as? NSHTTPURLResponse {
            print("status code: \(httpResponse.statusCode)")
            print("url: \(httpResponse.URL!)")
            print("headers:")
            for (key, value) in httpResponse.allHeaderFields {
                print("\t\(key): \(value)")
            }
        }

        if error != nil {
            // Handle HTTP request error
        }
        else {
            if let rawData = data {
                do {
                    // jsonResponse is either an NSArray or NSDictionary with String keys
                    let jsonResponse = try NSJSONSerialization.JSONObjectWithData(rawData, options: [])

                    // Conditionally
                    if let moviesJson = jsonResponse["results"] as? [[String: AnyObject]] {
                        for movieJson in moviesJson {
                            self.movies.append(Movie(parsedJson: movieJson))
                        }
                    }
                    else {
                        // Handle casting error
                    }

                }
                catch let error as NSError {
                    // Handle JSON parsing error
                    print("\(error.localizedDescription)")
                }
            }
            else {
                // Handle nil data object
            }
        }

        // Refresh table view on the main UI thread
        dispatch_async(dispatch_get_main_queue()) {
            self.moviesTableView.reloadData()
        }
    }
```

### Making an exception for App Transport Security (ATS)

### References
* Grok Swift
    * [Building URLs with NSURLComponents and NSURLQueryItems - Grok Swift](https://grokswift.com/building-urls/)
    * [Simple REST with Swift - Grok Swift](https://grokswift.com/simple-rest-with-swift/)
* [Network Programming - Codepath](https://guides.codepath.com/ios/Network-Programming)
* [NSURLSession - Ray Wenderlich](https://www.raywenderlich.com/110458/nsurlsession-tutorial-getting-started)
* [Making a network request in Swift - Treehouse](http://blog.teamtreehouse.com/making-network-request-swift)
* [How to make an HTTP call in Swift - Stack Overflow](http://stackoverflow.com/questions/24016142/how-to-make-an-http-request-in-swift)

## References
* Apple Developers
    * [UIApplicationDelegate](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIApplicationDelegate_Protocol/index.html)
    * [Background execution](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/BackgroundExecution/BackgroundExecution.html)
* [applicationWillEnterForeground vs applicationDidBecomeActive - Stack Overflow](http://stackoverflow.com/questions/3712979/applicationwillenterforeground-vs-applicationdidbecomeactive-applicationwillre)
* [Multithreading in iOS - Codepath](https://guides.codepath.com/ios/Multithreading-in-iOS)
