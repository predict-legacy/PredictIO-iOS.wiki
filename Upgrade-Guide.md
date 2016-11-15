This guide helps you upgrade your app across versions. It lists updates and the steps you should take to prepare your app for a migration.

### Upgrading from v3.1.0 to v3.2.0
Below you will find the changed Protocol and how to update them.
#### Delegate Methods
##### Departure Canceled
###### Objective-C
If you used this so far:
```Objective-C
- (void)departureCanceled:(PIOTripSegment *)tripSegment;
```
You have to update it to:
```Objective-C
- (void)canceledDeparture:(PIOTripSegment *)tripSegment;
```
###### Swift
If you used this so far:
```Swift
func departureCanceled(tripSegment: PIOTripSegment)
```
You have to update it to:
```Swift
func canceledDeparture(tripSegment: PIOTripSegment)
```
##### Transportation Mode
###### Objective-C
If you used this so far:
```Objective-C
- (void)transportationMode:(PIOTripSegment *)tripSegment;
```
You have to update it to:
```Objective-C
- (void)detectedTransportationMode:(PIOTripSegment *)tripSegment;
```
###### Swift
If you used this so far:
```Swift
func transportationMode(tripSegment: PIOTripSegment)
```
You have to update it to:
```Swift
func detectedTransportationMode(tripSegment: PIOTripSegment)
```
##### Arrival Suspected
###### Objective-C
If you used this so far:
```Objective-C
- (void)arrivalSuspected:(PIOTripSegment *)tripSegment;
```
You have to update it to:
```Objective-C
- (void)suspectedArrival:(PIOTripSegment *)tripSegment;
```
###### Swift
If you used this so far:
```Swift
func arrivalSuspected(tripSegment: PIOTripSegment)
```
You have to update it to:
```Swift
func suspectedArrival(tripSegment: PIOTripSegment)
```
### Upgrading from v3.0.2 to v3.1.0
No changes required.

### Upgrading from v3.0.1 to v3.0.2
Below you will find the changed Protocol and how to update them.

#### Delegate Methods
##### Vacated Parking Canceled
###### Objective-C
If you used this so far:
```Objective-C
- (void)departureCanceled;
```
You have to update it to:
```Objective-C
- (void)departureCanceled:(PIOTripSegment *)tripSegment;
```
###### Swift
If you used this so far:
```Swift
func departureCanceled()
```
You have to update it to:
```Swift
func departureCanceled(tripSegment: PIOTripSegment)
```

### Upgrading from v3.0.0 to v3.0.1
No changes required.
