# Concurrency

## Grand Central Dispatch

### Serial and Concurrent Queues

```objective-c
import "MyViewController.h"

@interface MyViewController : UIViewController

@property (weak, nonatomic) IBOutlet UITextView *myTextView;
@property (weak, nonatomic) IBOutlet UIButton *serialButton;
@property (weak, nonatomic) IBOutlet UIButton *concurrentButton;

// Must be publically available for it to be called from another thread.
-(void)delayAndDisplay:(NSString*) queueType;
@end

@implementation MyViewController

- (void)sendJobToSerialQueue {
    // Creates a serial queue with a specified identifier.
    dispatch_queue_t serialQueue =
        dispatch_queue_create("mySerialQueue", DISPATCH_QUEUE_SERIAL);

    dispatch_async(serialQueue, ^{
        [self delayAndDisplay:@"Serial"];
    });
}

-(void)sendJobToConcurrentQueue {
    /**
        Gets a reference to one of the global concurrent queues.

        Global queues ranked by highest priority first:
        DISPATCH_QUEUE_PRIORITY_HIGH
        DISPATCH_QUEUE_PRIORITY_DEFAULT
        DISPATCH_QUEUE_PRIORITY_LOW
        DISPATCH_QUEUE_PRIORITY_BACKGROUND
    */
    dispatch_queue_t concurrentQueue =
        dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);

    dispatch_async(concurrentQueue, ^{
        [self delayAndDisplay:@"Concurrent"];
    });
}

-(void)delayAndDisplay:(NSString *)queueType {
    // Sleep
    [NSThread sleepForTimeInterval: 3.0];

    NSString *text = [[self myTextView] text];

    /**
        All UI updates must be done on the main thread, which
        can be referenced via `dispatch_get_main_queue`.
    */
    dispatch_async(dispatch_get_main_queue(), ^{
        [[self myTextView] setText:[NSString stringWithFormat:@"%@\n%@", text, queueType]];
    });
}

- (IBAction)onButtonTap:(id)sender {
    if(sender == _serialButton) {
        [self sendJobToSerialQueue];
    }
    else {
        [self sendJobToConcurrentQueue];
    }
}
@end
```

### References

* Apple Developer
    * [GCD Reference](https://developer.apple.com/library/ios/documentation/Performance/Reference/GCD_libdispatch_Ref/)
* [Creating dispatch queues in Swift 3 - Stack Overflow](http://stackoverflow.com/questions/37805885/how-to-create-dispatch-queue-in-swift-3)
* [Grand Central Dispatch - Ray Wenderlich](https://www.raywenderlich.com/79149/grand-central-dispatch-tutorial-swift-part-1)
* [GCD 101 - Hacking With Swift](https://www.hackingwithswift.com/read/9/3/gcd-101-dispatch_async)

## References
* Apple Developers
    * [UIApplicationDelegate](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIApplicationDelegate_Protocol/index.html)
    * [Background execution](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/BackgroundExecution/BackgroundExecution.html)
* [applicationWillEnterForeground vs applicationDidBecomeActive - Stack Overflow](http://stackoverflow.com/questions/3712979/applicationwillenterforeground-vs-applicationdidbecomeactive-applicationwillre)
* [Multithreading in iOS - Codepath](https://guides.codepath.com/ios/Multithreading-in-iOS)
