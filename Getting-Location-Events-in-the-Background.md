You need to enable background location updates for your App in order to receive location updates even when the application is in background. All you have to do is to add "App registers for location updates" under the "Required background modes" you can either use Xcode to add required background modes or edit plist file in a text editor and add following code.
```
<key>UIBackgroundModes</key>
<array>
  <string>location</string>
</array>
```
For iOS 8.0 or later, you need to add following key to your info.plist file i.e NSLocationAlwaysUsageDescription. This key should contain a text string, this text will be displayed when iOS display Locations services permission's alert in your app.
```
<key>NSLocationAlwaysUsageDescription</key>
<string>Data stays secure on your phone. GPS help us to detect arrivals and departures. Data will be posted anonymously.</string>
```
For iOS 10.0 or later, you need to add following key to your info.plist file i.e NSMotionUsageDescription. This key should contain a text string, this text will be displayed when iOS displayed device’s Motion & Fitness permission's alert in your app.
```
<key>NSMotionUsageDescription</key>
<string>Data stays secure on your phone. Motion activity help us to detect arrivals and departures. Data will be posted anonymously.</string>
```
