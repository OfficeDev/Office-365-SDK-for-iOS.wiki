The first code block below specifies the standard Podfile to use for your apps. The second code block gives a list of alternative syntaxes to access "nightlies" and other work in progress.

See [Podfile Reference] for more info.

[Podfile Reference]: https://guides.cocoapods.org/syntax/podfile.html

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios
xcodeproj 'yourProjectName'

pod 'Office365', '=0.9.0'
pod 'ADALiOS', '=1.2.2'
```

```ruby
pod 'Office365', :head
pod 'Office365', :path => '~/projects/ios-o365-sdk/'
pod 'Office365', :git => 'https://github.com/OfficeDev/Office-365-SDK-for-iOS', :branch => 'dev'
pod 'Office365', :git => 'https://github.com/OfficeDev/Office-365-SDK-for-iOS', :tag => '0.9.0'

pod 'Office365/Outlook'
pod 'Office365/OneNote'
```