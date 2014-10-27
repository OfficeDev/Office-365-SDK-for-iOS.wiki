Install Cocoapods: `sudo gem install cocoapods`. You may want to update your Ruby install first.

Create a Podfile in the folder where you'd like your project to be. In the podfile, you may declare any of the following dependencies. For more details, read the [Cocoapods Podfile Guide](http://guides.cocoapods.org/syntax/podfile.html#pod).

Command | Component
--------|----------
`pod 'Office365'` | Latest version of the complete Office365 SDK.<br />
`pod 'Office365/Outlook'` | Components needed for calling Outlook Services.<br />
`pod 'Office365/Files'` | Components needed for calling OneDrive for Business and SharePoint Files.<br />
`pod 'Office365/Directory'` | Components needed for calling AAD Graph Directory Services.<br />
`pod 'Office365/Discovery'` | Components needed for calling Discovery Services.<br />
`pod 'Office365/Lists'` | Components needed for calling SharePoint Lists Services.<br />

Don't forget to also install the ADALiOS dependency:<br />
`pod 'ADALiOS', '~>1.0.0'` <br />
Versions after 1.0.2 are not as stable.

To install the dependencies run `pod install` from the project directory.

Finally, open the workspace (not the project): `open simple-exchange-app.xcworkspace`