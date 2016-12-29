# Objective C

## Properties

```objective-c
#import <Foundation/Foundation.h>
#import "Address.h"

@interface Person : NSObject
/**
 Defaults:
    readwrite, atomic, strong
 As opposed to:
    readonly, nonatomic, weak
 */
@property (nonatomic, strong) NSString *name;
@property (nonatomic, strong) Address *address;
@end
```

The `@synthesize` keyword in the `.m` file is implied, and automatically generates setters and getters for each property.

## Constants

Header file:

```objective-c
#import <Foundation/Foundation.h>
#import "Address.h"

@interface Person : NSObject
/**
    extern keyword makes the constant available to other classes.

    const keyword makes the pointer immutable.

    constants are not namespaced in Objective-C.
 */
extern NSString const *PERSON_NAME_KEY;
extern NSString const *PERSON_ADDRESS_KEY;

@property (nonatomic, strong) NSString *name;
@property (nonatomic, strong) Address *address;

+ (Person*) initFromDictionary:(NSDictionary*) dict;

@end
```

Implementation:

```objective-c
#import "Person.h"

@implementation Person

NSString const *PERSON_NAME_KEY = @"name";
NSString const *PERSON_ADDRESS_KEY = @"address";

+ (Person*)initFromDictionary:(NSDictionary *)dict {
    Person *person = [[Person alloc] init];

    person.name = dict[PERSON_NAME_KEY];
    person.address = dict[PERSON_ADDRESS_KEY];

    return person;
}
@end
```

### References
* [const keyword positioning - StackOverflow](http://stackoverflow.com/questions/2082799/significance-of-const-keyword-positioning-in-variable-declarations)

## References
* Apple Developer
    * [Introduction to Objective C](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/Introduction/Introduction.html)
* [Online Obj C compiler with Foundation - JDoodle](https://www.jdoodle.com/execute-objective-c-online)
* [Objective-C Tutorial - RyPress](http://rypress.com/tutorials/objective-c)
