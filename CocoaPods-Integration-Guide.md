### Download CocoaPods
[CocoaPods](https://cocoapods.org/) is a dependency manager for Objective-C, which automates and simplifies the process of using 3rd-party libraries like 'PredictIO-iOS' in your projects.

CocoaPods is distributed as a ruby gem, and is installed by running the following commands in Terminal app:
```ruby
$ sudo gem install cocoapods
$ pod setup
```
> Depending on your Ruby installation, you may not have to run as sudo to install the CocoaPods gem.

### Create a Podfile
Project dependencies to be managed by CocoaPods are specified in a file called Podfile. Create this file in the same directory as your Xcode project (.xcodeproj) file:
```ruby
$ touch Podfile
$ open -a Xcode Podfile
```
Copy and paste the following lines into the Xcode window:
```ruby
platform :ios, '7.0'
pod 'PredictIO-iOS'
```
> You shouldn’t use TextEdit to edit the pod file because TextEdit likes to replace standard quotes with more graphically appealing quotes. This can cause CocoaPods to get confused and display errors, so it’s best to just use Xcode or another programming text editor.

###Install Dependencies
Now you can install the dependencies in your project:
```ruby
$ pod install
```
From now on, be sure to always open the generated Xcode workspace (.xcworkspace) instead of the project file when building your project

