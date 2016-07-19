1. Add SDK files to your project: File -> Add Files to "YourApp.xcodeproject"
* Find and select the folder that contains the SDK
* Make sure that Copy items into destination folder (if needed) is checked
* Set Folders to Create groups for any added folders
* Select the target that you want to add the SDK to
2. Verify that libPredictIO.a has been added to the Link Binary With Libraries Build Phase for the target you want to use the SDK with
* Select your Project in the Project Navigator
* Select the target you want to enable the SDK for
* Select the Build Phases tab
* Open the Link Binary With Libraries Phase

If lib files are not listed, drag and drop the them from your Project Navigator to the Link Binary With Libraries phase
