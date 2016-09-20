### Integrate predict.io lib
##### Add SDK files to your project:
+ Select File -> Add Files to "YourApp.xcodeproject"
+ Find and select the folder that contains the SDK (PredictIO.h and libPredictIO.a)
+ Click "Options", if options section is not visible
+ Make sure that "Copy items if needed" is checked
+ Set "Added Folders" to "Create groups"
+ Select the target that you want to add the SDK to

##### Verify that libPredictIO.a has been added to the Link Binary With Libraries Build Phase
* Select your Project in the Project Navigator
* Select the target you want to enable the SDK for
* Select the Build Phases tab
* Open the "Link Binary With Libraries" Phase

_If lib file is not listed, drag and drop them from your Project Navigator to the "Link Binary With Libraries" phase_

### Frameworks Integration
Add AdSupport, AVFoundation, CoreBluetooth, CoreLocation, CoreMotion, CoreTelephony, ExternalAccessory and SystemConfiguration frameworks libraries to your Link Binary With Libraries Build Phase

1. Select your Project in the Project Navigator
2. Select the target you want to enable the SDK for
3. Select the Build Phases tab
4. Open the "Link Binary With Libraries" Phase
5. Click the + to add a new library
6. Find AdSupport in the list and add it

_Repeat Steps 5 and 6 again for AVFoundation, CoreBluetooth, CoreLocation, CoreMotion, CoreTelephony, ExternalAccessory and SystemConfiguration Frameworks_
