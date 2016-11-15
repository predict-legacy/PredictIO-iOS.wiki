### Permissions

#### Required Background Modes

You need to add the **Location Updates** background mode to your app's capabilities; you can either use Xcode's UI or edit the `Info.plist` file.

**In Xcode**

![Enable Location Updates Background Mode in Xcode](images/enable-background-location.png)

**Modify `Info.plist`**

```xml
<key>UIBackgroundModes</key>
<array>
  <string>location</string>
</array>
```

### iOS >8.0
For iOS 8.0 or later, you need to add `NSLocationAlwaysUsageDescription` key to your `Info.plist` file. This key should contain a text string, this text will be displayed when iOS displays Locations services permission's alert in your app.

```xml
<key>NSLocationAlwaysUsageDescription</key>
<string>Data stays secure on your phone. GPS will help us to detect arrivals and departures. Data will be posted anonymously.</string>
```

### iOS >10.0

For iOS 10.0 or later, you need to add `NSMotionUsageDescription` key to your `Info.plist file`. This key should contain a text string, this text will be displayed when iOS displays device’s Motion & Fitness permission's alert in your app.

```xml
<key>NSMotionUsageDescription</key>
<string>Data stays secure on your phone. Motion activity will help us to detect arrivals and departures. Data will be posted anonymously.</string>
```

### Importing PredictIO

#### Using CocoaPods
If you are using `use_frameworks!` in your Pod file, you need to import PredictIO in your Swift file.

```Swift
import PredictIO
```
#### Using Bridging Header
Since predict.io SDK has been developed using Objective-C, to import Objective-C files in Swift code, you need an Objective-C bridging header to expose those files to Swift. The bridging header must be named using the following format "ProjectName-Bridging-Header.h". For more details please check the official [Apple documentation](https://developer.apple.com/library/content/documentation/Swift/Conceptual/BuildingCocoaApps/MixandMatch.html).

### Setting up the SDK
#### Overview
* [Instantiate predict.io](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#instantiate-predictio) - Instantiate predict.io and setup the delegate.
* [Start predict.io](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#start-predictio) - Start getting call backs from predict.io.
* [Stop predict.io](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#stop-predictio) - Stop getting call backs from predict.io.
* [Kick start GPS](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#kick-start-gps) - Manually activate GPS for a short period of time.
* [Get predict.io status](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#predictio-status) - Check status of predict.io, whether it is active or not.
* [Get the device identifier](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#device-identifier) - An alphanumeric string that uniquely identifies a device to predict.io.
* [Set Custom Parameters](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#custom-parameters) - Set custom parameters which can then be sent to a user defined webhook URL.
* [Set Webhook URL](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#webhook-url) - Set a webhook URL where all the detected events can then be forwarded along with the custom parameters. This webhook will not support additional authentication. So any additional validation of legitimate requests must take place.
* [Home and work zones](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#home-and-work-zones) - Get home and work zones detected by predict.io
* [Clear zones history](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#clear-zones-history) - Clear historic zone data which is used to predict different zones like home or work zones

#### Details
##### Instantiate Predict.io
Here we instantiate Predict.io, set the API key and its delegate.
```Swift
// Implement PredictIODelegate in your AppDelegate and instantiate Predict.io Object
func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {

...
    // The following code sample instantiate PredictIO SDK and sets the delegate method:
    let predictIO: PredictIO = PredictIO.sharedInstance()
    predictIO.delegate = self
    predictIO.apiKey = "YOUR-API-KEY"
...
}
```
##### Start Predict.io
This starts predict.io if the delegate and the API-Key are set, otherwise it returns an Error.
```Swift
/*
 * This starts predict.io if delegate and API-Key are set, otherwise it returns an Error
 * @param handler: The argument to the completion handler block is an error object that contains
 * the description of the error. If predict.io is started successfully, then error object is nil
 */

func startWithCompletionHandler(handler: (error: NSError) -> Void);
```
###### Sample code
```Swift
PredictIO.sharedInstance().startWithCompletionHandler ({
    (error: NSError?) in
    if (error != nil) {
        print("\(error!.description)")
    }
})
```
##### Stop Predict.io
```Swift
func stop()
```
###### Sample code
```Swift
PredictIO.sharedInstance().stop()
```
##### Kick Start GPS
Manually activate the GPS for a short period of time.
```Swift
/*
 * Manually activate the GPS for short period of time i.e. 90 seconds
 * predict.io manages the GPS for an optimal battery performance
 * if you need a more precise location updates in didUpdateLocations: method
 * use this method to make sure that the GPS is active.
 */
func kickStartGPS()
```
###### Sample code
```Swift
PredictIO.sharedInstance().kickStartGPS()
```
##### Predict.io Status
This method returns the status of Predict.io, PredictIOStatus (i.e. if it is active or not).
```Swift
/*
 * This method returns predict.io's status, PredictIOStatus (i.e. if it is active or not).
 * Discussion: PredictIOStatus represents the current predict.io state.
 * PredictIOStatusActive: predict.io is in a working, active state.
 * PredictIOStatusLocationServicesDisabled: predict.io is not in a working state as the location services are disabled.
 * PredictIOStatusInsufficientPermission: predict.io is not in a working state as the permissions to use location services are not provided by the user.
 * PredictIOStatusInActive: predict.io has not been started. It is in inactive state.
 */
func status() -> PredictIOStatus
```
###### Sample code
```Swift
let status = PredictIO.sharedInstance().status()
```
##### Device Identifier
An alphanumeric string that uniquely identifies a device to predict.io.
```Swift
/*
 * An alphanumeric string that uniquely identifies a device to the predict.io
 */
func deviceIdentifier() -> String
```
###### Sample Code
```Swift
let deviceIdentifier = PredictIO.sharedInstance().deviceIdentifier()
```
##### Custom Parameters
Set custom parameters which can be sent to an app defined webhook URL.
```Swift
/*
 * Set custom parameters which can be sent to an app defined webhook URL
 * @param key: Key to identify a custom parameter value
 * @param value: Custom parameter value
 */
func setCustomParameter(key: String, value: String)
```
###### Sample Code
```Swift
PredictIO.sharedInstance().setCustomParameter(key: "device_token", value: "ABC123")
```
##### Webhook URL
Set a webhook URL where all detected events are forwarded to, along with the custom parameters. Please note that this webhook does not support any additional authentication. So any additional validation of legitimate requests must take place at developer end.
```Swift
/*
  Set a webhook URL where all detected events are forwarded to, along with the custom parameters.
 * This webhook does not support additional authentication. So any additional validation of legitimate requests must take place.
 * @param url: The webhook URL
 */
func setWebhookURL(url: String)
```
###### Sample Code
```Swift
PredictIO.sharedInstance().setWebhookURL(url: "https://www.example.com/send_notification")
```
##### Home and Work Zones
Use the following properties to get the home and work zones.
```Swift
/* Home zone of the user detected by PredicIO */
let homeZone: PIOZone

/* Work zone of the user detected by PredicIO */
let workZone: PIOZone
```
##### Clear Zone History
 Clear historic zone data which is used to predict different zones like home or work zones.
```Swift
/*
 * Clear historic zone data which is used to predict different zones like home or work zones
 */
func clearZoneHistory()
```
###### Sample Code
```Swift
PredictIO.sharedInstance().clearZoneHistory()
```
### PIOTripSegment
PIOTripSegment represents a trip segment that contains departure location, departure time, arrival location, arrival time and transportation mode for this segment.
```Swift
class PIOTripSegment: NSObject {
    /**  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events */
    let UUID: NSString
    /** Location from where the user departed */
    let departureLocation: CLLocation
    /** Location where the user arrived and ended the trip */
    let arrivalLocation: CLLocation
    /** Time of departure */
    let departureTime: NSDate
    /** Time of arrival */
    let arrivalTime: NSDate
    /** Predicted mode of transportation */
    let transportationMode: TransportationMode
    /** Departure Zone */
    let departureZone: PIOZone
    /** Arrival Zone */
    let arrivalZone: PIOZone
}
```
### Transportation Mode
Transportation mode represents mode of transportation that is predicted by predict.io during the trip
```Swift
enum TransportationMode: Int {
    // current transportation mode is Undetermined
    case Undetermined
    // current transportation mode is Car
    case Car
    // current transportation mode is other than Car
    case NonCar
}
```
### Home & Work Zones
predict.io predicts user home and work zones after some days/trips of tracker activation.
##### PIOZone
```Swift
enum PIOZoneType : Int {
    case other = 0
    case home
    case work
}

class PIOZone: NSObject {
    let zoneType: PIOZoneType
    let radius: CLLocationDistance
    let center: CLLocationCoordinate2D
}
```
PIOZone is a data object which contains information about particular zone.
* **`Center:`** The center point (latitude, longitude) of zone.
* **`Radius:`** The radius of a  zone which at the moment is always 100m.
* **`ZoneType:`** Zone type could be other, home, work.

#### Zone Information in PIOTripSegment:
Departed and arrived event zone information is present in PIOTripSegment object returned in particular event callback. A user is considered to be in a particular zone if event location lies within the radius of that zone.

### SDK Functions
#### Overview
* [Departing](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#departing) - Invoked when the user is about to depart.
* [Departed](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#departed) - Invoked when the user has just departed.
* [Canceled Departure](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#canceled-departure) - Invoked when the last departure event is unable to validate.
* [~~Departure Canceled~~](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Guide#departure-canceled) - Invoked when the last departure event is unable to validate.
* [Detected Transportation Mode](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#detected-transportation-mode) - Invoked when transportation mode is detected.
* [~~Transportation Mode~~](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#transportation-mode) - Invoked when transportation mode is detected.
* [Suspected Arrival](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#suspected-arrival) - Invoked when predict.io suspects that the user has just arrived.
* [~~Arrival Suspected~~](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#arrival-suspected) - Invoked when predict.io suspects that the user has just arrived.
* [Arrived](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#arrived) - Invoked when the user has just arrived at the destination.
* [Searching In Perimeter](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#searching-in-perimeter) - Invoked when the user is searching for a parking space at a specific location.
* [Stationary After Arrival](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#stationary-after-arrival) - Invoked after few minutes of arriving at the destination and detects if the user is stationary or not.
* [Traveled By Airplane](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#traveled-by-airplane) - Invoked when predict.io detects that the user has travelled a large distance.
* [Did Update Location](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#did-update-location) - Invoked when new location information is received from location services.

#### Event Callbacks Flow Diagram
![Event Callbacks Flow](https://www.predict.io/GitHub/PredictIOEventsFlow.png)

#### Details
##### Departing
This method is invoked when predict.io detects that the user is about to depart
```Swift
/* This method is invoked when predict.io detects that the user is about to depart
 * from his location and is approaching to his vehicle
 * @param tripSegment: PIOTripSegment contains details about departing event
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 */
func departing(tripSegment: PIOTripSegment!)
```
##### Departed
This method is invoked when predict.io detects that the user has just departed
```swift
/* This method is invoked when predict.io detects that the user has just departed
 * from his location and have started a new trip
 * @param tripSegment: PIOTripSegment contains details about departure event
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 *  departureTime: Time of departure
 */
func departed(tripSegment: PIOTripSegment)
```
##### Canceled Departure
This method is invoked when predict.io is unable to validate the last departure event.
```Swift
/* This method is invoked when predict.io is unable to validate the last departure event.
 * This can be due to invalid data received from sensors or the trip amplitude, i.e. If the
 * trip takes less than 2 minutes (120 seconds) or the distance travelled is less than 1km
 * @param tripSegment: PIOTripSegment contains details about canceled departure event
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 *  departureTime: Time of departure
 *  transportationMode: Mode of transportation
 *  departureZone: Departure zone
 */
func canceledDeparture(tripSegment: PIOTripSegment)
```

##### ~~Departure Canceled~~ [Deprecated from 3.2.0]
This method is invoked when predict.io is unable to validate the last departure event.
```Swift
/* This method is invoked when predict.io is unable to validate the last departure event.
 * This can be due to invalid data received from sensors or the trip amplitude, i.e. If the
 * trip takes less than 2 minutes (120 seconds) or the distance travelled is less than 1km
 * @param tripSegment: PIOTripSegment contains details about departure canceled event
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 *  departureTime: Time of departure
 *  transportationMode: Mode of transportation
 *  departureZone: Departure zone
 */
func departureCanceled(tripSegment: PIOTripSegment)
```
##### Detected Transportation Mode
This method is invoked when predict.io detects a transportation mode
```Swift
/* This method is invoked when predict.io detects transportation mode
 * @param tripSegment: PIOTripSegment contains details about user's transportation mode
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 *  departureTime: Time of departure
 *  transportationMode: Mode of transportation
 */
func detectedTransportationMode(tripSegment: PIOTripSegment)
```
##### ~~Transportation Mode~~ [Deprecated from 3.2.0]
This method is invoked when predict.io detects a transportation mode
```Swift
/* This method is invoked when predict.io detects transportation mode
 * @param tripSegment: PIOTripSegment contains details about user's transportation mode
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 *  departureTime: Time of departure
 *  transportationMode: Mode of transportation
 */
func transportationMode(tripSegment: PIOTripSegment)
```
##### Suspected Arrival
This method is invoked when predict.io suspects that the user has just arrived
```Swift
/* This method is invoked when predict.io suspects that the user has just arrived
 * at his location and have ended a trip
 * Most of the time it is followed by a confirmed Arrived event
 * If you need only confirmed arrival events, use Arrived method (below) instead
 * @param tripSegment: PIOTripSegment contains details about suspected arrival event
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 *  arrivalLocation: The Location where the user arrived and ended the trip
 *  departureTime: Time of departure
 *  arrivalTime: Time of arrival
 *  transportationMode: Mode of transportation
 */
func suspectedArrival(tripSegment: PIOTripSegment)
```
##### ~~Arrival suspected~~ [Deprecated from 3.2.0]
This method is invoked when predict.io suspects that the user has just arrived
```Swift
/* This method is invoked when predict.io suspects that the user has just arrived
 * at his location and have ended a trip
 * Most of the time it is followed by a confirmed Arrived event
 * If you need only confirmed arrival events, use Arrived method (below) instead
 * @param tripSegment: PIOTripSegment contains details about arrival suspected event
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 *  arrivalLocation: The Location where the user arrived and ended the trip
 *  departureTime: Time of departure
 *  arrivalTime: Time of arrival
 *  transportationMode: Mode of transportation
 */
func arrivalSuspected(tripSegment: PIOTripSegment)
```
##### Arrived
This method is invoked when predict.io detects that the user has just arrived at destination.
```Swift
/* This method is invoked when predict.io detects that the user has just arrived at destination
 * @param tripSegment: PIOTripSegment contains details about arrival event
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 *  arrivalLocation: The Location where the user arrived and ended the trip
 *  departureTime: Time of departure
 *  arrivalTime: Time of arrival
 *  transportationMode: Mode of transportation
 */
func arrived(tripSegment: PIOTripSegment)
```
##### Searching in perimeter
This method is invoked when predict.io detects that the user is searching for a parking space at a specific location in his/her car.
```Swift
/* This method is invoked when predict.io detects that the user is searching for a
 * parking space around a specific location
 * @param location: Location where predict.io identifies that user is searching for a parking space
 */
func searchingInPerimeter(searchingLocation: CLLocation!)
```
##### Stationary after arrival
This method is invoked after few minutes of arriving at the destination and detects if the user is stationary or not.
```Swift
/* This method is invoked after few minutes of arriving at the destination and detects if the user is stationary or not
 * @param tripSegment: PIOTripSegment contains details about stationary after arrival
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 *  arrivalLocation: The Location where the user arrived and ended the trip
 *  departureTime: Time of departure
 *  arrivalTime: Time of arrival
 *  transportationMode: Mode of transportation
 *  departureZone: Departure zone
 *  arrivalZone: Arrival Zone
 *  stationary: User activity status as stationary or not
 */
func beingStationaryAfterArrival(tripSegment: PIOTripSegment)
```
##### Traveled by airplane
This method is invoked when predict.io detects that the user has traveled by airplane.
```Swift
/* This method is invoked when predict.io detects that the user has traveled by airplane and
 * just arrived at destination, this event is independent of usual vehicle trip detection and
 * will not have predecessor departed event
 * @param tripSegment: PIOTripSegment contains details about traveled by airplane event
 * @discussion: The following properties are populated currently
 *  UUID: Unique ID for a trip segment
 *  departureLocation: The Location from where the user started journey
 *  arrivalLocation: The Location where the user arrived and ended the journey
 *  departureTime: Time of departure
 *  arrivalTime: Time of arrival
 */
func traveledByAirplane(tripSegment: PIOTripSegment)
```
##### Did Update Location
This method is invoked when new location information is received from location services
```Swift
/* This is invoked when new location information is received from location services
 * Implemented this method if you need raw GPS data, instead of creating a new location manager,
 * as it is not recommended to use multiple location managers in a single app
 * @param location: New location
 */
func didUpdateLocation(location: CLLocation!)
```

### Notifications
```Swift
/* These notifications are sent out after the equivalent delegate message is called.
 * The params of delegate message are sent as a dictionary and can be fetched from
 * the userInfo property of NSNotification.
 */
 let PIODepartingNotification: String
 let PIODepartedNotification: String
 let PIOCanceledDepartureNotification: String
 @available(*, deprecated) let PIODepartureCanceledNotification: String   //deprecated from 3.2.0
 let PIODetectedTransportationModeNotification: String
 @available(*, deprecated) let PIOTransportationModeNotification: String  //deprecated from 3.2.0
 let PIOSuspectedArrivalNotification: String
 @available(*, deprecated) let PIOArrivalSuspectedNotification: String    //deprecated from 3.2.0
 let PIOArrivedNotification: String
 let PIOSearchingParkingNotification: String
 let PIOStationaryAfterArrivalNotification: String;
 let PIOTraveledByAirplaneNotification: String;
```
## Remote Notifications Using predict.io
predict.io's SDK also provides a mechanism which can be used to send remote notifications to the user's device when a departure or arrival event is detected. To trigger these notifications, the SDK provides the following two methods,

```Swift
func setCustomParameter(key: String, andValue value: String)
func setWebhookURL(url: String)
```
To send a remote notification to an iOS device, the device token of that device is needed. Once the device token is fetched by using the appropriate iOS API, it needs to be sent to predict.io's servers. To do this, use the setCustomParameter method. The key should be  **'device_token'** and the value should be the actual device token.
```Swift
PredictIO.sharedInstance().setCustomParameter("device_token", andValue: "ABC123")
```
In order to deliver successfully a remote notification, please notice that the server will actually originate the remote notification. In technical terms, this server is called the provider. Whenever a departure or arrival event is detected, predict.io's SDK can communicate with the provider using a HTTP callback which should be implemented by the provider. The provider HTTP callback URL can be set using the method setWebhookURL.
```Swift
PredictIO.sharedInstance().setWebhookURL(url: "https://api.example.com/send_notification")
```
As soon as the departure or arrival event is detected, the predict.io SDK would send the appropriate event to the webhook URL along with the device token. The provider at the webhook URL will send a remote notification to that specific device based on event detected.
