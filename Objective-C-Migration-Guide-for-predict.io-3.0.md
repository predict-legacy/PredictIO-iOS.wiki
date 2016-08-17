predict.io 3.0 is a major release of the previously known ParkTAG SDK, an SDK used to build a parking app for iOS. The new structure of the SDK, opens up a wide range of new use cases outside parking

As a major release, following semantic versioning conventions,version 3.0 introduces several changes with its new architecture.

This guide is provided in order to ease the transition for existing applications using ParkTag 2.x to the latest SDK version, as well as explain the new design and structure. 

## Overview
* [Import Headers](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#import-headers)
* [Instantiate the SDK](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#instantiate-the-sdk)
* [Starting the SDK](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#starting-the-sdk)
* [Stop the SDK](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#stop-the-sdk)
* [Kick Start GPS](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#kick-start-gps)
* [Implementing the Protocol](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#implementing-the-protocol)
* [Delegate Methods](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#delegate-methods)
  * [Vacating Parking](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#vacating-parking)
  * [Vacated Parking](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#vacated-parking)
  * [Vacated Parking Canceled](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#vacated-parking-canceled)
  * [Vehicle Parked Suspected](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#vehicle-parked-suspected)
  * [Vehicle Parked](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#vehicle-parked)
  * [Searching Parking](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#searching-parking)
  * [Transportation Mode](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Migration-Guide-for-predict.io-3.0#transportation-mode)

## Import Headers
We have changed the header file for our SDK to support new features. If you are using the old version of the header file:
```Objective-C
#import "Parktag.h"
```
You have to update it to:
```Objective-C
#import "PredictIO.h"
```

## Instantiate the SDK
To initiate the SDK and setting up the delegate you used this so far: 
```Objective-C
 Parktag *parktag = [Parktag sharedInstance];
 parktag.delegate = self;
 parktag.apiKey = @"YOUR-API-KEY";
```
You have to update it to:
```Objective-C
 PredictIO *predictIO = [PredictIO sharedInstance];
 predictIO.delegate = self;
 predictIO.apiKey = @"YOUR-API-KEY";
```

## Starting the SDK
To start the SDK you used this so far:
```Objective-C
 [[Parktag sharedInstance] startWithCompletionHandler:^(NSError *error) {
        if (error) {
            NSLog(@"Error : %@", [error description]);
        }
    }];
```
You have to update it to:
```Objective-C
 [[PredictIO sharedInstance] startWithCompletionHandler:^(NSError *error) {
        if (error) {
            NSLog(@"Error : %@", [error description]);
        }
   }];
```

## Stop the SDK
To stop the SDK you used this so far.
```Objective-C
 [[Parktag sharedInstance] stop];
```
You have to update it to:
```Objective-C
 [[PredictIO sharedInstance] stop];
```

## Kick Start GPS
To kick start GPS you used this so far:
```Objective-C
 [[Parktag sharedInstance] kickStartGPS];
```
You have to update it to:
```Objective-C
 [[PredictIO sharedInstance] kickStartGPS];
```

## Implementing the Protocol
We've changed the protocol of our SDK. If you were implementing the old version of the protocol:
```Objective-C
 <ParktagDelegate>
```
You have to update it to:
```Objective-C
 <PredictIODelegate>
```

## Delegate Methods 
We have changed the call back functions of the SDK. Instead of multiple parameters we are now using the new PIOTripSegment object that also includes the transportation mode. Please note that the transportation mode is provided in a separate SDK callback function. For more details on the PIOTripSegment [click here](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Guide#piotripsegment). 
Below you find the list of changed functions and how to update them.
### Vacating Parking
If you used this so far:
```Objective-C
- (void)vacatingParking:(CLLocation *)location;
```
You have to update it to:
```Objective-C
- (void)departing:(PIOTripSegment *)tripSegment;
```

### Vacated Parking
If you used this so far:
```Objective-C
- (void)vacatedParking:(CLLocation *)location 
             startTime:(NSDate *)startTime;
```
You have to update it to:
```Objective-C
- (void)departed:(PIOTripSegment *)tripSegment;
```

### Vacated Parking Canceled
If you used this so far:
```Objective-C
- (void)vacatedParkingCanceled;
```
You have to update it to:
```Objective-C
- (void)departureCanceled;
```

### Vehicle Parked Suspected
If you used this so far:
```Objective-C
- (void)vehicleParkedSuspected:(CLLocation *)location 
                     startTime:(NSDate *)startTime 
                      stopTime:(NSDate *)stopTime;
```
You have to update it to:
```Objective-C
- (void)arrivalSuspected:(PIOTripSegment *)tripSegment;
```

### Vehicle Parked
If you used this so far:
```Objective-C
- (void)vehicleParked:(CLLocation *)location 
            startTime:(NSDate *)startTime 
             stopTime:(NSDate *)stopTime;
```
You have to update it to:
```Objective-C
- (void)arrived:(PIOTripSegment *)tripSegment;
```

### Searching Parking
If you used this so far:
```Objective-C
- (void)searchingParking:(CLLocation *)location;
```
You have to update it to:
```Objective-C
- (void)searchingInPerimeter:(CLLocation *)searchingLocation;
```

### Transportation Mode
To use the transportation mode, you have to add this:
```Objective-C
- (void)transportationMode:(PIOTripSegment *)tripSegment;
```
_For a complete reference of the API, please check out our [API documentation and usage guide](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Guide)._