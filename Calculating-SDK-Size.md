Our SDK is shipped as a binary only dynamic framework, and with this we ship with iOS Simulator code, architecture devices for each iPhone types and bitcode to allow the App Store to perform smart slicing of apps delivered for specific device versions.

What ends up on the user's device is _one single_ version of all of this code which is many times smaller than the size of our SDK when downloaded directly from Github.

The aim of this document is to help you understand how much size impact our SDK has on an App Store download has for one of your users.

## 1. Create an Archive

Firstly create an archive of your app _before_ our SDK is integrated, this serves as our reference point.

![archive-app](https://i.imgur.com/XtR6pRW.png)

## 2. Install SDK

Follow your preferred [SDK installation instructions](https://github.com/predict-io/PredictIO-iOS) for Carthage or CocoaPods.

## 3. Create another Archive

Now with the SDK installed, create another archive as in Step 1.

### 4. Copy Archives

Copy both archives into a new folder, and open this folder in your terminal.

### 5. Download Size Calculator

```bash
curl -s https://gist.githubusercontent.com/kierangraham/81350b3add0890b61dcd75a7bb0a124e/raw/86dd2782524faf7c05b7e8a9c9501f611b5ff44a/app_store_diff.sh > app_store_diff.sh
chmod +x app_store_diff.sh
```

### 6. Run it!

With the _two_ archives in the directory along with the calculator script

```
./app_store_diff.sh
```

![calculator-output](https://i.imgur.com/PRl41Zj.jpg)