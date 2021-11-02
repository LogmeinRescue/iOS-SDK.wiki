Your development system must meet the following requirements:

* Xcode: Version 11.0 or newer (iOS SDK 13)
* App Deployment target: iOS 12.0 or later
* Extension Deployment target: iOS 12.0 or later
* Supported architectures: arm64, x86_64
* Supported device types: iPhone, iPad and iPod Touch

**Important:** The `LMICoreMedia` framework uses the OpenSSL library for secure communication. By using our product, you may be subject to different software export regulations that apply in your country.

**Important:** The SDK links Apple `CoreBluetooth` framework to send information about the device's Bluetooth state (is it switched on/off). To protect user privacy, Apple requires apps that access the Bluetooth interface to statically declare the intent to do so. 
If your app's deployment target is
* below iOS13, include the `NSBluetoothPeripheralUsageDescription` and `NSBluetoothAlwaysUsageDescription` key in your app's `Info.plist` file and provide a purpose string for this key.
* iOS13 or later, you should only add `NSBluetoothAlwaysUsageDescription`. This message will be displayed to your user.

You must, nevertheless, provide it, otherwise, your app will be rejected by Apple.

**Important:** The Chinese Ministry of Industry and Information Technology (MIIT) requested that CallKit functionality be deactivated in all apps available on the China App Store. The Rescue In-App Support iOS SDK uses CallKit framework, but its use is restricted to outside of China. If you get a message about this from Apple after your app review process, all you have to do is to reply to that message stating that CallKit usage is restricted to outside of China.

# Stored Values

The SDK may store session-related information using `UserDefaults` with the `com.logmein.rescuesdk` prefix.

**Important:** Modifying these values is strongly discouraged as it may result in unexpected behavior.