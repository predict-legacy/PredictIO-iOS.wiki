predict.io 3.0 is the major release of the previously known ParkTAG SDK, a delightful parking solution for iOS, that now is made available for a wide range of new uses cases. As a major release, following Semantic Versioning conventions, 3.0 introduces several changes with its new architecture.

This guide is provided in order to ease the transition of existing applications using Parktag 2.X to the latest SDK, as well as explain the new design and structure.

## Instantiate SDK
To initiate the SDK and setting up delegate. 
```Swift
 var parktag: Parktag = Parktag.sharedInstance()
 parktag.delegate = self
 parktag.apiKey = "YOUR-API-KEY"
```
You should update it to:
```Swift
 var predictIO: PredictIO = PredictIO.sharedInstance()
 predictIO.delegate = self
 predictIO.apiKey = "YOUR-API-KEY"
```
## Starting SDK
To start SDK.
```Swift
 Parktag.sharedInstance().startWithCompletionHandler({(error: NSError) -> Void in
       if error != nil {
           print("Error : \(error.description)")
       }
 })
```
You should update it to:
```Swift
 PredictIO.sharedInstance().startWithCompletionHandler({(error: NSError) -> Void in
       if error != nil {
           print("Error : \(error.description)")
       }
 })
```
## Stop SDK
To stop SDK.
```Swift
 Parktag.sharedInstance().stop()
```
You should update it to:
```Swift
 PredictIO.sharedInstance().stop()
```
## Kick Start GPS
For kick start GPS.
```Swift
 Parktag.sharedInstance().kickStartGPS()
```
You should update it to:
```Swift
 PredictIO.sharedInstance().kickStartGPS()
```
## Implementing Protocol
We've changed the protocol of our SDK. If you were implementing the old version of protocol.
```Swift
 ParktagDelegate
```
You should update it to:
```Swift
 PredictIODelegate
```
## Delegate Methods 
We have changed the call back functions of SDK, instead of multiple parameters we are using PIOTripSegment object and we also detect the transportation mode which is provided in separate SDK call back function, for more details on PIOTripSegment [click here](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#piotripsegment). Below is the list of changed functions.

### Vacating Parking
```Swift
 func vacatingParking(location: CLLocation!)
```
You should update it to:
```Swift
 func departing(tripSegment: PIOTripSegment!)
```
### Vacated Parking
```Swift
 func vacatedParking(location: CLLocation!, startTime: NSDate!)
```
You should update it to:
```Swift
 func departed(tripSegment: PIOTripSegment!)
```
### Vacated Parking Canceled
```Swift
 func vacatedParkingCanceled()
```
You should update it to:
```Swift
 func departureCanceled()
```

### Vehicle Parked Suspected
```Swift
 func vehicleParkedSuspected(vacatedLocation: CLLocation!, parkedLocation: CLLocation!, vacatedTime: NSDate!, parkedTime stopTime: NSDate!)
```
You should update it to:
```Swift
 func arrivalSuspected(tripSegment: PIOTripSegment!)
```

### Vehicle Parked
```Swift
 func vehicleParked(vacatedLocation: CLLocation!, parkedLocation: CLLocation!, vacatedTime: NSDate!, stopTime: NSDate!)
```
You should update it to:
```Swift
 func arrived(tripSegment: PIOTripSegment!)
```

### Searching Parking
```Swift
 func searchingParking(location: CLLocation!)
```
You should update it to:
```Objective-C
 func searchingInPerimeter(searchingLocation: CLLocation!)
```

### Transportation Mode
You should add this 
```Swift
 func transportationMode(transportationMode: TransportationMode)
```
_For a complete reference of the API, please check out our [API documentation and usage guide](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide)._