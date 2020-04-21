The Rescue SDK is written in Swift and consists of the following:

| Module  | Description | Required |
| ------------- | ------------- | ------------- |
| RescueCore  | The RescueCore framework is the main framework you need to connect to the Rescue support system. With the core framework, you can create Rescue support sessions with chat functionality and device information transmission. The RescueCore framework provides methods to stream your app's screen to the Rescue Technician Console as well as access to the laser pointer and whiteboard functionality. | Required |
| LMICoreMedia  | The LMICoreMedia framework provides methods to stream your client's camera to the Rescue Technician Console, as well as access to the VoIP audio functionality. | Optional |
| RescueBroadcast | The RescueBroadcast framework provides methods to broadcast the client's device screen to the Rescue Technician Console. | Optional |

You must have a LogMeIn Rescue + Mobile Account. You can get a trial mobile license at the [LogMeIn Rescue website](https://secure.logmeinrescue.com/uk/helpdesk/createmobiletrial.aspx).

**Important:** Before you start, [read more about the legal requirements](https://secure.logmeinrescue.com/welcome/webhelp/EN/SDKi/MobileSDK/c_riossdk_req.html#concept_C0470F7F15814AE8B04E915B37B249D6) on using the camera streaming module.

# Step One. Integrating the SDK

## Option One: Integrate the SDK via CocoaPods (Recommended)

The easiest way to use Rescue SDKs is via CocoaPods. Add each module you want to use to your Podfile as follows:

```
target 'YourAppTarget' 
   do use_frameworks! 
   pod 'RescueSDK/Core' 
end
```

To use the camera stream:

```
target 'YourAppTarget' 
    do use_frameworks! 
    pod 'RescueSDK/Core' 
    pod 'RescueSDK/LMICoreMedia' 
end
```

To use the broadcast feature:

```
target 'YourAppTarget' do 
    use_frameworks! 
    pod 'RescueSDK/Core' 
    pod 'RescueSDK/Broadcast
end

target 'YourBroadcastTarget' do 
    use_frameworks! 
    pod 'RescueSDK/Broadcast' 
end
```

## Option Two: Manually Import the SDK frameworks

Get the SDK from the [https://github.com/LogmeinRescue/ios-SDK](https://github.com/LogmeinRescue/ios-SDK).

**Important:** You don't need to resolve any library or framework dependencies manually. Just make sure to select Link frameworks automatically in build settings.

Add the Rescue frameworks to your project:
1. Go to the **Build Phases** tab.
2. Add the Rescue frameworks under **Link Binary With Libraries**.
3. Add the Rescue frameworks under **Embed Framework**.
4. Add a new build phase.
5. Select **Code Sign On Copy** to sign the embedded frameworks.
6. Set your build settings on the **Build Settings** tab:

| Settings  | Task |
| ------------- | ------------- |
| Framework search directory | Add the folder where you placed the Rescue frameworks to **Framework Search Path**. |
| Embedded Swift code | Set **Embedded Content Contains Swift code** to `Yes`, as the framework uses the Swift language. |

To add the Broadcast feature:

1. Go to the **Build Phases** tab.
2. Add the RescueBroadcast frameworks under **Link Binary With Libraries**.
3. Add the RescueBroadcast frameworks under **Embed Framework**.
4. Add a new build phase.
5. Select **Code Sign On Copy** to sign the embedded frameworks.
6. Set your build settings on the **Build Settings** tab:

| Settings  | Task |
| ------------- | ------------- |
| Framework search directory | Add the folder where you placed the Rescue frameworks to **Framework Search Path**. |
| Embedded Swift code | Set **Embedded Content Contains Swift code** to `Yes`, as the framework uses the Swift language. |

# Step Two. Configure Bluetooth Access Notification

Apps that access the Bluetooth interface must statically declare the intent to do so. Add an entry to your `Info.plist` file with the following key: `NSBluetoothPeripheralUsageDescription`.

If your app does not use the Bluetooth interface for other purposes, you can provide a notification like this: "Bluetooth is used to help support technicians to diagnose issues on your device."

# Step Three. Configure Local Notifications

The SDK automatically displays local notifications. However, you must register the preferred method for notifying the user, using the following code:

* **Objective-C**

```objective-c
UNUserNotificationCenter* center = [UNUserNotificationCenter currentNotificationCenter];
[center requestAuthorizationWithOptions:UNAuthorizationOptionAlert             
    completionHandler:^(BOOL granted, NSError * _Nullable error) { }];
```

* **Swift**

```swift
let center = UNUserNotificationCenter.current()
center.requestAuthorization(options: [.alert]) { (granted, error) in }
```

# Step Four. Generate an API key

1. Log in to your Rescue account at [logmeinrescue.com](https://secure.logmeinrescue.com/account/login).
2. Select Admin Center from the menu on the top right. 

    The Admin Center is displayed.
3. On the **Global Settings** tab, click **Manage API keys** under **API Key**.

    The API Keys window is displayed.
4. Click **Create new API key**.
5. Enter the Bundle ID of your app.

    **Note:** The Bundle ID is the unique identifier of your app. See the [iOS Developer Library](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/ConfiguringYourApp/ConfiguringYourApp.html) documentation on finding and setting the ID.
6. Click **Create**.

   A 40 character API key is generated for your app. You must provide the key when initiating a Rescue session and ensure the following:

    * The key is enabled.
    * **Tip:** You can edit and disable API keys anytime by clicking .
    * The key and the channel ID both belong to the same company.