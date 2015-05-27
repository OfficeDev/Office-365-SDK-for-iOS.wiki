Work in progress takes place in the `dev` branch. Stable work is merged into `master`. The repo is tagged with a version number and an updated podspec is pushed to the CocoaPods specs repo at least once a month.

We follow [Semantic Versioning], but that doesn't mean much since we're still before v1.0.0. So instead, we increment the build number (i.e. the `x` in `0.0.x`) for updates which we believe are backwards compatible, and we increment the minor number (i.e. the `y` in `0.y.0`) for updates which introduce breaking changes.

[Semantic Versioning]: http://semver.org

We strongly recommend you choose a specific build or minor version while developing (e.g. `=0.9.1` or `~>0.9.1`) and update to a later build or minor version only when you're ready to test and make adjustments.

If you'd like to develop with the latest code in this repo, follow the instructions from the [Podfile Syntax Reference](https://guides.cocoapods.org/syntax/podfile.html#pod) to specify an alternate branch for your pod. For example, use the following syntax to use the latest from the dev branches:

```ruby
pod 'Office365', :git => 'https://github.com/OfficeDev/Office-365-SDK-for-iOS', :branch => 'dev'
pod 'orc', :git => 'https://github.com/msopentech/orc-for-ios', :branch => 'dev'
```