predict.io 3.0 is the major release of the previously known ParkTAG SDK, a delightful parking solution for iOS, that now is made available for a wide range of new uses cases. As a major release, following Semantic Versioning conventions, 3.0 introduces several changes with its new architecture.

This guide is provided in order to ease the transition of existing applications using Parktag 2.X to the latest SDK, as well as explain the new design and structure. 

_In predict.io 3.0 instead of multiple parameters we are using PIOTripSegment object for more details [click here](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Guide#piotripsegment)_

## Import Headers
We've changed the header file for our SDK to support new feature. If you were including the old version of header file
```Objective-C
#import "Parktag.h"
```
You should update it to:
```Objective-C
#import "PredictIO.h"
```

## Instantiate SDK
To initiate the SDK and setting up delegate. 
```Objective-C
 Parktag *parktag = [Parktag sharedInstance];
 parktag.delegate = self;
 parktag.apiKey = @"YOUR-API-KEY";
```
You should update it to:
```Objective-C
 PredictIO *predictIO = [PredictIO sharedInstance];
 predictIO.delegate = self;
 predictIO.apiKey = @"YOUR-API-KEY";
```

## Starting SDK
To start SDK.
```Objective-C
 [[Parktag sharedInstance] startWithCompletionHandler:^(NSError *error) {
        if (error) {
            NSLog(@"Error : %@", [error description]);
        }
    }];
```
You should update it to:
```Objective-C
 [[PredictIO sharedInstance] startWithCompletionHandler:^(NSError *error) {
        if (error) {
            NSLog(@"Error : %@", [error description]);
        }
   }];
```

## Stop SDK
To stop SDK.
```Objective-C
 [[Parktag sharedInstance] stop];
```
You should update it to:
```Objective-C
 [[PredictIO sharedInstance] stop];
```

## Kick Start GPS
For kick start GPS.
```Objective-C
 [[Parktag sharedInstance] kickStartGPS];
```
You should update it to:
```Objective-C
 [[PredictIO sharedInstance] kickStartGPS];
```

## Implementing Protocol
We've changed the protocol of our SDK. If you were implementing the old version of protocol.
```Objective-C
 <ParktagDelegate>
```
You should update it to:
```Objective-C
 <PredictIODelegate>
```

## Delegate Methods 
We also changed the call back functions of SDK. We also detect the transport mode and provide it in SDK call back functions. Below is the list of changed function.

### Vacating Parking
```Objective-C
- (void)vacatingParking:(CLLocation *)location;
```
You should update it to:
```Objective-C
- (void)departing:(PIOTripSegment *)tripSegment;
```

### Vacated Parking
```Objective-C
- (void)vacatedParking:(CLLocation *)location 
             startTime:(NSDate *)startTime;
```
You should update it to:
```Objective-C
- (void)departed:(PIOTripSegment *)tripSegment;
```

### Vacated Parking Canceled
```Objective-C
- (void)vacatedParkingCanceled;
```
You should update it to:
```Objective-C
- (void)departureCanceled;
```

### Vehicle Parked Suspected
```Objective-C
- (void)vehicleParkedSuspected:(CLLocation *)location 
                     startTime:(NSDate *)startTime 
                      stopTime:(NSDate *)stopTime;
```
You should update it to:
```Objective-C
- (void)arrivalSuspected:(PIOTripSegment *)tripSegment;
```

### Vehicle Parked
```Objective-C
- (void)vehicleParked:(CLLocation *)location 
            startTime:(NSDate *)startTime 
             stopTime:(NSDate *)stopTime;
```
You should update it to:
```Objective-C
- (void)arrived:(PIOTripSegment *)tripSegment;
```

### Searching Parking
```Objective-C
- (void)searchingParking:(CLLocation *)location;
```
You should update it to:
```Objective-C
- (void)searchingInPerimeter:(CLLocation *)searchingLocation;
```

### Transportation Mode
You should add this:
```Objective-C
/* This method is invoked when predict.io detects transportation mode
 * @param: transportationMode: Mode of transportation
 */
- (void)transportationMode:(TransportationMode)transportationMode;
```
_For a complete reference of the API, please check out our [API documentation and usage guide](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Guide)._