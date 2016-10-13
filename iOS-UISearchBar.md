# UISearchBar

## Cancel button

```swift
class MyController: UIViewController, UISearchBarDelegate {
    // Called when search bar obtains focus.  I.e., user taps on the search bar to enter text.
    func searchBarTextDidBeginEditing(searchBar: UISearchBar) {
        searchBar.showsCancelButton = true
    }

    func searchBarCancelButtonClicked(searchBar: UISearchBar) {
        searchBar.text = nil
        searchBar.showsCancelButton = false

        // Removes focus from the search bar.
        searchBar.endEditing(true)

        // Perform any necessary work.  E.g., repopulating a table view
        // if the search bar performs filtering.
    }
}
```

## Embedding `UISearchBar` in Navigation Bar

### References

* [UISearchBar in Navigationbar - StackOverflow](http://stackoverflow.com/questions/5095477/uisearchbar-in-navigationbar)

## References

* [ResignFirstResponder vs endEditing - StackOverflow](http://stackoverflow.com/questions/29882775/resignfirstresponder-vs-endediting-for-keyboard-dismissal)
