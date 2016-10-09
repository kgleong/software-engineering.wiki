# Cocoa Pods

Search for third party packages at [https://cocoapods.org/](https://cocoapods.org/).

## Creating a Pod

```bash
pod lib create <module name>
```

## Troubleshooting

```bash
# Clears the Xcode project cache
rm -rf ~/Library/Developer/Xcode/DerivedData/

# Clears the pod cache
pod cache clean --all
```

### Versioning

Use the following convention when versioning: `MAJOR.MINOR.PATCH`

| Position | Description |
| -------- | ----------- |
| `MAJOR` | incompatible API changes have been made. |
| `MINOR` | functionality has been added, and backwards-compatibility has been maintained |
| `PATCH` | backwards-compatible fixes have been incorporated |

## Updating a Pod

1. Make changes
1. Update version in `.podspec` file.
1. Commit changes and tag commit with `git tag <version>`
1. Push tag and commit to remote:
    * `git push origin master`
    * `git push origin --tags`
1. Run `pod spec lint <Pod name>.podspec` to validate the Pod's configuration
1. Push to CocoaPods: `pod trunk push <Pod name>.podspec`

### References
* [Making a CocoaPod - CocoaPods](https://guides.cocoapods.org/making/making-a-cocoapod.html)
* [Creating Your First CocoaPod - TutsPlus](https://code.tutsplus.com/tutorials/creating-your-first-cocoapod--cms-24332)
* [Semantic Versioning](http://semver.org/)
