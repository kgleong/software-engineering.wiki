# `UITableView`

## Dynamic cell height

Always use estimated row height:

`tableView.estimatedRowHeight = 100.0`

Automatic sizing uses AutoLayout constraints to calculate height.

`tableView.rowHeight = UITableViewAutomaticDimension`

Both `estimatedRowHeight` and `UITableViewAutomaticDimension` must be set.
