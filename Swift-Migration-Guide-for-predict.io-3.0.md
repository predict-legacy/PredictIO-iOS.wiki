predict.io 3.0 is a major release of the previously known ParkTAG SDK, an SDK used to build a parking app for iOS. The new structure of the SDK, opens up a wide range of new use cases outside parking

As a major release, following semantic versioning conventions, version 3.0 introduces several changes with its new architecture.

This guide is provided in order to ease the transition for existing applications using ParkTag 2.x to the latest SDK version, as well as explain the new design and structure.

## Overview
* [Instantiate the SDK](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Migration-Guide-for-predict.io-3.0#instantiate-the-sdk)
* [Starting the SDK](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Migration-Guide-for-predict.io-3.0#starting-the-sdk)
* [Stop the SDK](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Migration-Guide-for-predict.io-3.0#stop-the-sdk)
* [Kick Start GPS](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Migration-Guide-for-predict.io-3.0#kick-start-gps)
* [Implementing the Protocol](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Migration-Guide-for-predict.io-3.0#implementing-the-protocol)
* [Delegate Methods](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Migration-Guide-for-predict.io-3.0#delegate-methods)

## Instantiate the SDK
To initiate the SDK and setting up the delegate you used this so far:
```Swift
 var parktag: Parktag = Parktag.sharedInstance()
 parktag.delegate = self
 parktag.apiKey = "YOUR-API-KEY"
```
You have to update it to:
```Swift
 var predictIO: PredictIO = PredictIO.sharedInstance()
 predictIO.delegate = self
 predictIO.apiKey = "YOUR-API-KEY"
```
## Starting the SDK
To start the SDK you used this so far:
```Swift
 Parktag.sharedInstance().startWithCompletionHandler({(error: NSError) -> Void in
       if error != nil {
           print("Error : \(error.description)")
       }
 })
```
You have to update it to:
```Swift
 PredictIO.sharedInstance().startWithCompletionHandler({(error: NSError) -> Void in
       if error != nil {
           print("Error : \(error.description)")
       }
 })
```
## Stop the SDK
To stop the SDK you used this so far:
```Swift
 Parktag.sharedInstance().stop()
```
You have to update it to:
```Swift
 PredictIO.sharedInstance().stop()
```
## Kick Start GPS
To kick start GPS you used this so far:
```Swift
 Parktag.sharedInstance().kickStartGPS()
```
You have to update it to:
```Swift
 PredictIO.sharedInstance().kickStartGPS()
```
## Implementing the Protocol
We've changed the protocol of our SDK. If you were implementing the old version of the protocol:
```Swift
 ParktagDelegate
```
You have to update it to:
```Swift
 PredictIODelegate
```
## Delegate Methods
We have changed the call back functions of the SDK. Instead of multiple parameters we are now using the new PIOTripSegment object that also includes the transportation mode. Please note that the transportation mode is provided in a separate SDK callback function, For more details on the PIOTripSegment [click here](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#piotripsegment).
Below you find the list of changed functions and how to update them.

### Vacating Parking
if you used this so far:
```Swift
 func vacatingParking(location: CLLocation!)
```
You have to update it to:
```Swift
 func departing(tripSegment: PIOTripSegment!)
```
### Vacated Parking
if you used this so far:
```Swift
 func vacatedParking(location: CLLocation!, startTime: NSDate!)
```
You have to update it to:
```Swift
 func departed(tripSegment: PIOTripSegment!)
```
### Vacated Parking Canceled
if you used this so far:
```Swift
 func vacatedParkingCanceled()
```
You have to update it to:
```Swift
 func canceledDeparture()
```

### Vehicle Parked Suspected
if you used this so far:
```Swift
 func vehicleParkedSuspected(vacatedLocation: CLLocation!, parkedLocation: CLLocation!, vacatedTime: NSDate!, parkedTime stopTime: NSDate!)
```
You have to update it to:
```Swift
 func suspectedArrival(tripSegment: PIOTripSegment!)
```

### Vehicle Parked
if you used this so far:
```Swift
 func vehicleParked(vacatedLocation: CLLocation!, parkedLocation: CLLocation!, vacatedTime: NSDate!, stopTime: NSDate!)
```
You have to update it to:
```Swift
 func arrived(tripSegment: PIOTripSegment!)
```

### Searching Parking
If you used this so far:
```Swift
 func searchingParking(location: CLLocation!)
```
You have to update it to:
```Objective-C
 func searchingInPerimeter(searchingLocation: CLLocation!)
```

### Transportation Mode
To use the transportation mode, you have to add this:
```Swift
 func detectedTransportationMode(transportationMode: TransportationMode)
```
_For a complete reference of the API, please check out our [API documentation and usage guide](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide)._
