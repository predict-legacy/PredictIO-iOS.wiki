### Frameworks Integration
Add CoreMotion, CoreLocation, CoreTelephony, AdSupport, AVFoundation, CoreBluetooth, SystemConfiguration and ExternalAccessory frameworks libraries to your Link Binary With Libraries Build Phase

1. Select your Project in the Project Navigator
2. Select the target you want to enable the SDK for
3. Select the Build Phases tab
4. Open the Link Binary With Libraries Phase
5. Click the + to add a new library
6. Find CoreLocation in the list and add it
Repeat Steps 5 and 6 again for CoreTelephony, CoreMotion, AdSupport, AVFoundation, CoreBluetooth, SystemConfiguration and ExternalAccessory Frameworks

### Background location permissions
In order to receive location updates, you need to enable background location updates for your App. Even when the application is running in the background. All you have to do is add "App registers for location updates" under the "Required background modes". You can either edit the plist file in a text editor and add the following code. You canalso use Xcode to add required background modes.
```
<key>UIBackgroundModes</key>
<array>
  <string>location</string>
</array>
```
Additionally for iOS 8.0+, you need to add one more key to your info.plist file i.e NSLocationAlwaysUsageDescription. This key should contain a text string. This text will be displayed when iOS displays Locations services permission's alerts in your app.
```
<key>NSLocationAlwaysUsageDescription</key>
<string>Data stays secure on your phone. GPS will help you find parking. Vacancy will be posted anonymously.</string>
```