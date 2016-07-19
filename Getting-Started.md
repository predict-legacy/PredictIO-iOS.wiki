# Using CocoaPods
## Download CocoaPods
[CocoaPods](https://cocoapods.org/) is a dependency manager for Objective-C, which automates and simplifies the process of using 3rd-party libraries like AFNetworking in your projects.

CocoaPods is distributed as a ruby gem, and is installed by running the following commands in Terminal.app:
```ruby
$ sudo gem install cocoapods
$ pod setup
```
> Depending on your Ruby installation, you may not have to run as sudo to install the cocoapods gem.

## Create a Podfile
Project dependencies to be managed by CocoaPods are specified in a file called Podfile. Create this file in the same directory as your Xcode project (.xcodeproj) file:
```ruby
$ touch Podfile
$ open -a Xcode Podfile
```
Copy and paste the following lines into the Xcode window:
platform :ios, '7.0'
pod 'AFNetworking', '~> 0.10.0'
> You shouldn’t use TextEdit to edit the pod file because TextEdit likes to replace standard quotes with more graphically appealing quotes. This can cause CocoaPods to get confused and display errors, so it’s best to just use Xcode or another programming text editor.

##Install Dependencies
Now you can install the dependencies in your project:
```ruby
$ pod install
```
From now on, be sure to always open the generated Xcode workspace (.xcworkspace) instead of the project file when building your project

# If not using cocoapods
1. Add SDK files to your project: File -> Add Files to "YourApp.xcodeproject"
* Find and select the folder that contains the SDK
* Make sure that Copy items into destination folder (if needed) is checked
* Set Folders to Create groups for any added folders
* Select the target that you want to add the SDK to
2. Verify that libPredictIO.a has been added to the Link Binary With Libraries Build Phase for the target you want to use the SDK with
* Select your Project in the Project Navigator
* Select the target you want to enable the SDK for
* Select the Build Phases tab
* Open the Link Binary With Libraries Phase

If lib files are not listed, drag and drop the them from your Project Navigator to the Link Binary With Libraries phase

# Frameworks Integration
Add CoreMotion, CoreLocation, CoreTelephony, AdSupport, AVFoundation, CoreBluetooth, SystemConfiguration and ExternalAccessory frameworks libraries to your Link Binary With Libraries Build Phase

1. Select your Project in the Project Navigator
2. Select the target you want to enable the SDK for
3. Select the Build Phases tab
4. Open the Link Binary With Libraries Phase
5. Click the + to add a new library
6. Find CoreLocation in the list and add it
Repeat Steps 5 and 6 again for CoreTelephony, CoreMotion, AdSupport, AVFoundation, CoreBluetooth, SystemConfiguration and ExternalAccessory Frameworks

# Enabling background location updates

You need to enable background location updates for your App in order to receive location updates even when application is in background, All you have to do is add "App registers for location updates" under the "Required background modes" you can either edit plist file in a text editor and add following code or can use Xcode to add required background modes.

Additionally for iOS 8 you need two add two more keys to your info.plist file i.e NSLocationAlwaysUsageDescription and NSLocationWhenInUseUsageDescription, these keys will contain text that will be displayed when iOS display Locations services permission's alert.

```
<key>UIBackgroundModes</key>
<array>
<string>location</string>
</array>
```

Additionally for iOS 8.0+, you need to add one more key to your info.plist file i.e NSLocationAlwaysUsageDescription. This key should contain a text string, this text will be displayed when iOS display Locations services permission's alert in your app.

```
<key>NSLocationAlwaysUsageDescription</key>
<string>Data stays secure on your phone. GPS will help you find parking. Vacancy will be posted anonymously.</string>
```