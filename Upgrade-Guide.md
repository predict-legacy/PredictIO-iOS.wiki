This guide helps you upgrade your app across versions. It lists updates and the steps you should take to prepare your app for a migration or new version.

### Upgrading from v3.0.1 to v3.0.2
Below you find the changed function and how to update them.

#### Listener Methods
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
