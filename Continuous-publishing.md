The iOS SDK is currently in **preview**. The repo is tagged and an updated podspec is pushed to the CocoaPods specs repo each Thursday.

Work in progress takes place in the `dev` branch. Stable work is merged into `master`.

We follow [Semantic Versioning], but that doesn't mean much since we're still before v1.0.0. So instead, we increment the build number (i.e. the `x` in `0.0.x`) for updates which we believe are backwards compatible, and we increment the minor number (i.e. the `y` in `0.y.0`) for updates which introduce breaking changes.

[Semantic Versioning]: http://semver.org

We strongly recommend you choose a specific build or minor version while developing (e.g. `=0.9.0` or `~>0.9.0`) and update to a later build or minor version only when you're ready to test and make adjustments.