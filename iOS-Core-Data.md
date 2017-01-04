# Core Data

## Initializing the Core Data Stack

### References

## Core Data Objects

### `NSEntityDescription`

Describes an entity, which includes its attributes and relationships.

Each `NSEntityDescription` is associated with multiple `NSPropertyDescription` objects, each which define the properties for an entity.

Properties are are to entities what instance variables are to classes.

Relationships are defined by `NSRelationshipDescription : NSPropertyDescription` objects, which are also associated with an entity.

### `NSManagedObjectModel`

Contains a collection of entities.

### `NSPersistentStoreCoordinator`

### `NSFetchRequest`

### `NSFetchedRequestController`

## References

* Apple Developer
    * [Initializing the Core Data Stack](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CoreData/InitializingtheCoreDataStack.html)
    * [NSManagedObjectModel](https://developer.apple.com/reference/coredata/nsmanagedobjectmodel)
    * [NSEntityDescription](https://developer.apple.com/reference/coredata/nsentitydescription)

* [Getting Started with Core Data - Ray Wenderlich](https://www.raywenderlich.com/115695/getting-started-with-core-data-tutorial)
* [Adding Core Data to an existing project - Purely Web Design](http://purelywebdesign.co.uk/tutorial/add-coredata-to-an-exiting-swift-2-0-project/)
* [Core Data from Scratch - Tuts Plus](https://code.tutsplus.com/tutorials/core-data-from-scratch-data-model--cms-21161)
* [Core Data Overview - Obj-C.io](https://www.objc.io/issues/4-core-data/core-data-overview/)
