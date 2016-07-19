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