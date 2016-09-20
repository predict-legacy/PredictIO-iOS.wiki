### Importing Objective-C into Swift
To import a set of Objective-C files in Swift code, we rely on Objective-C bridging header to expose those files to Swift. Bridging header must named in following formate "ProjectName-Bridging-Header.h". Navigate to your project build settings and find the “Swift Compiler – Code Generation” section. Next to “Objective-C Bridging Header” you will need to add the name/path of your header file. We can import Objective-C classes using #import statements. Any class listed in this file will be able to be accessed from your swift classes.

### Setting up the SDK
#### Overview
* [Instantiate predict.io](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#instantiate-predictio) - Instantiate predict.io and setup the delegate.
* [Start predict.io](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#start-predictio) - Start getting call backs from predict.io.
* [Stop predict.io](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#stop-predictio) - Stop getting call backs from predict.io.
* [Kick start GPS](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#kick-start-gps) - Manually activate GPS for a short period of time.
* [Get predict.io status](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#predictio-status) - Check status of predict.io, whether it is active or not.
* [Get the device identifier](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#device-identifier) - An alphanumeric string that uniquely identifies a device to predict.io.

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
###### Sample code
```Swift
let deviceIdentifier = PredictIO.sharedInstance().deviceIdentifier()
```
### PIOTripSegment
PIOTripSegment represents a trip segment that contains departure location, departure time, arrival location, arrival time and transportation mode for this segment.
```Swift
class PIOTripSegment: NSObject {
    /** Location from where the user departed */
    let departureLocation: CLLocation
    /** Start time of trip */
    let departureTime: NSDate
    /** Location where the user arrived and ended the trip */
    let arrivalLocation: CLLocation
    /** Stop time of trip */
    let arrivalTime: NSDate
    /** Predicted mode of transportation */
    let transportationMode: TransportationMode
    /** Trip Segment UUID */
    let UUID: NSString
}
```

### SDK Functions
#### Overview
* [Departing](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#departing) - Invoked when the user is about to depart.
* [Departed](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#departed) - Invoked when the user has just departed.
* [Departure Canceled](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#departure-canceled) - Invoked when the last departure event is unable to validate.
* [Transportation Mode](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#transportation-mode) - Invoked when transportation mode is detected.
* [Arrival Suspected](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#arrival-suspected) - Invoked when predict.io suspects that the user has just arrived.
* [Arrived](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#arrived) - Invoked when the user has just arrived at the destination.
* [Searching In Perimeter](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#searching-in-perimeter) - Invoked when the user is searching for a parking space at a specific location.
* [Did Update Location](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#did-update-location) - Invoked when new location information is received from location services.

####Details
##### Departing
This method is invoked when predict.io detects that the user is about to depart
```Swift
/* This method is invoked when predict.io detects that the user is about to depart
 * from his location and is approaching to his vehicle
 * @param tripSegment: PIOTripSegment having "departing" event information
 * @discussion: At this point only the following properties will be populated,
 *   departureLocation: The Location from where the user departed
 *   UUID: Trip Segment UUID
 */
func departing(tripSegment: PIOTripSegment!)
```
##### Departed
This method is invoked when predict.io detects that the user has just departed
```Swift
/* This method is invoked when predict.io detects that the user has just departed
 * from his location and have started a new trip
 * @param tripSegment: PIOTripSegment have "departed" event information
 * @discussion: At this point only the following properties will be populated,
 *   departureLocation: The Location from where the user departed
 *   departureTime: Start time of the trip
 *   UUID: Trip Segment UUID
 */
func departed(tripSegment: PIOTripSegment)
```
##### Departure canceled
This method is invoked when predict.io is unable to validate the last departure event.
```Swift
/*
 * This method is invoked when predict.io is unable to validate the last departure event.
 * This can be due to invalid data received from sensors or the trip amplitude.
 * i.e. If the trip takes less than 2 minutes(120 seconds) or the distance travelled is less than 1km
 */
func departureCanceled()
```
##### Transportation Mode
This method is invoked when predict.io detects a transportation mode
```Swift
/* This method is invoked when predict.io detects a transportation mode
 * @param tripSegment: PIOTripSegment have "transportation Mode" event information
 * @discussion: At this point only the following properties will be populated,
 *  departureLocation: The Location from where the user departed
 *  departureTime: Start time of trip
 *  transportationMode: Mode of transportation
 *  UUID: Trip Segment UUID
 */
func transportationMode(tripSegment: PIOTripSegment)
```
##### Arrival suspected
This method is invoked when predict.io suspects that the user has just arrived
```Swift
/* This method is invoked when predict.io suspects that the user has just arrived
 * at his location and have ended a trip
 * Most of the time it is followed by a confirmed arrivedAtLocation event
 * If you need only confirmed arrival events, use arrivedAtLocation method (below) instead
 * @param tripSegment: PIOTripSegment have arrivalSuspected event information
 * @discussion: At this point only the following properties will be populated,
 *  departureLocation: The Location from where the user departed
 *  departureTime: Start time of trip
 *  arrivalLocation: The Location where the user arrived and ended the trip
 *  arrivalTime: Stop time of trip
 *  transportationMode: Mode of transportation
 *  UUID: Trip Segment UUID
 */
func arrivalSuspected(tripSegment: PIOTripSegment)
```
##### Arrived
This method is invoked when predict.io detects that the user has just arrived at destination.
```Swift
/* This method is invoked when predict.io detects that the user has just arrived at destination
 * @param tripSegment: PIOTripSegment have "arrived" event information
 * @discussion: At this point only the following properties will be populated,
 *  departureLocation: The Location from where the user departed
 *  departureTime: Start time of trip
 *  arrivalLocation: The Location where the user arrived and ended the trip
 *  arrivalTime: Stop time of trip
 *  transportationMode: Mode of transportation
 *  UUID: Trip Segment UUID
 */
func arrived(tripSegment: PIOTripSegment)
```
##### Searching in perimeter
This method is invoked when predict.io detects that the user is searching for a parking space at a specific location in his/her car.
```Swift
/*
 * This method is invoked when predict.io detects that the user is searching for a
 * parking space around a specific location
 * @param location: Location where predict.io identifies that user is searching for a parking space
 */
func searchingInPerimeter(searchingLocation: CLLocation!)
```
##### Did update location
This method is invoked when new location information is received from location services
```Swift
/*
 * This is invoked when new location information is received from location services
 * Implemented this method if you need raw GPS data, instead of creating a new location manager,
 * as it is not recommended to use multiple location managers in a single app
 * @param location: New location
 */
func didUpdateLocation(location: CLLocation!)
```

## Notifications
```Objective-C
/*
 * These notifications are sent out after the equivalent delegate message is called.
 * The params of delegate message are sent as a dictionary and can be fetched from the userInfo property of NSNotification.
 */
NSString *const PIODepartingNotification;
NSString *const PIODepartedNotification;
NSString *const PIODepartureCanceledNotification;
NSString *const PIOArrivalSuspectedNotification;
NSString *const PIOArrivedNotification;
NSString *const PIOSearchingParkingNotification;
NSString *const PIOTransportationModeNotification;
```
