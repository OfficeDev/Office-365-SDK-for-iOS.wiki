# Creating a new podspec version

1. Complete and commit all changes for the new version in the dev branch. Updating the podspec should be the *very last step*.
2. Update `s.version` in the Office365.podspec file in the root of the repo in the dev branch as the final commit.

  > **NOTE** The `s.source` hash automatically determines the git tag to use from the `s.version` number.

3. Merge all of these commits from dev to master branch.
4. Tag this latest commit of the master branch with the same version specified in the podspec.
5. Run `sudo gem update` to make sure you have the latest version of the Cocoapods gem on your machine.
6. Run `pod trunk me` to see if your system has a registered session with the Cocoapods trunk. If not, run `pod trunk register <...>` and look in your email to register a session. Follow the steps [here](http://guides.cocoapods.org/making/getting-setup-with-trunk.html) for best results.
7. If you need permission to upload to trunk, contact one of the current owners, listed in the latest podspec in the repo [here](https://github.com/CocoaPods/Specs/search?utf8=%E2%9C%93&q=Office365).

  > **TODO** Verify if this is how to find the list of current owners.

  A current owner can add you once you've registered with trunk by executing `pod trunk add-owner Office365 <your-email>`.

8. Now execute `pod trunk push Office365.podspec`. The podspec will be linted and then pushed to the repo.