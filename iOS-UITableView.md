# `UITableView`

## Dynamic cell height

Always use estimated row height:

`tableView.estimatedRowHeight = 100.0`

Automatic sizing uses AutoLayout constraints to calculate height.

`tableView.rowHeight = UITableViewAutomaticDimension`

Both `estimatedRowHeight` and `UITableViewAutomaticDimension` must be set.

## References
* [Simple UITableView - We Heart Swift](https://www.weheartswift.com/how-to-make-a-simple-table-view-with-ios-8-and-swift/)
* [Basic Preferences Screen - Codepath](http://guides.codepath.com/ios/Form-Input#example-basic-preferences-page-revisited)
* [UITableView with multiple sections - Apoorv Mote](http://blog.apoorvmote.com/uitableview-with-multiple-sections-ios-swift/)
