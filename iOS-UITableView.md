# `UITableView`

## `UITableViewDelegate` and `UITableViewDatasource`

A view controller at a minimum must adhere to the `UITableViewDelegate` and `UITableViewDatasource` protocols.

```swift
```

## Infinite scroll

## Pull to refresh

`UIRefreshControl`s are designed to work only with `UITableView`s or `UITableViewController`s.

```swift
import UIKit

class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource {
    @IBOutlet weak var tableView: UITableView!

    var refreshControl = UIRefreshControl()

    override func viewDidLoad() {
        super.viewDidLoad()

        /*
            A UIRefreshControl sends a `valueChanged` event to signal
            when a refresh should occur.
        */
        refreshControl.addTarget(self, action: #selector(ViewController.refresh), for: .valueChanged)
        tableView.addSubview(refreshControl)
    }

    @objc private func refresh() {
        ...
        // Hide refresh control
        if refreshControl.isRefreshing {
            refreshControl.endRefreshing()
        }
    }
```

### References
* [Pull to refresh - Andrew Bancroft](https://www.andrewcbancroft.com/2015/03/17/basics-of-pull-to-refresh-for-swift-developers/#regular-view-controller)

## Dynamic cell height

To allow AutoLayout to dynamically size `UITableViewCell` instances, the following two lines are necessary in a view controller.

```swift
tableView.estimatedRowHeight = 100.0
tableView.rowHeight = UITableViewAutomaticDimension
```

Usually, cell height is defined by the `tableView:heightForRowAtIndexPath` method from the `UITableViewDelegate` protocol.

`estimatedRowHeight` gives the `tableView` an approximate height for each cell. This value is used to calculate scroll bar heights and positioning, among other things.

`tableView.estimatedRowHeight = 100.0`

Automatic sizing uses AutoLayout constraints to calculate height.

`tableView.rowHeight = UITableViewAutomaticDimension`

Both `estimatedRowHeight` and `UITableViewAutomaticDimension` must be set.

### References

* Apple Developer
    * [Working with self sizing table view cells](https://developer.apple.com/library/content/documentation/UserExperience/Conceptual/AutolayoutPG/WorkingwithSelf-SizingTableViewCells.html)
* [Self sizing cells - App Coda](https://www.appcoda.com/self-sizing-cells/)

## References
* [Simple UITableView - We Heart Swift](https://www.weheartswift.com/how-to-make-a-simple-table-view-with-ios-8-and-swift/)
* [Basic Preferences Screen - Codepath](http://guides.codepath.com/ios/Form-Input#example-basic-preferences-page-revisited)
* [UITableView with multiple sections - Apoorv Mote](http://blog.apoorvmote.com/uitableview-with-multiple-sections-ios-swift/)
