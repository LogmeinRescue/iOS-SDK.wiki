To broadcast the iOS device screen you have to add a broadcast upload extension target to your app. You must initiate a Rescue support session from your app then ask the user to start the screen sharing with your extension.

**Important**: Broadcasting is only available for iOS 11 or higher.

# Enable App Groups on your app

The app and the extension must communicate with each other. The Rescue SDK uses app groups for that purpose. To enable data sharing, use [Xcode](https://developer.apple.com/xcode/) or the [iOS Developer portal](https://developer.apple.com/) to enable app groups for the app and the extension. App groups are in the **Target's Setting's Capabilities** tab. You must use the same identifier for both the app and the extension.

* **Objective-C**

```objective-c
RescueSession.sharedInstance.appGroup = @"YourAppGroup";
```

* **Swift**

```swift
RescueSession.sharedInstance.appGroup = "YourAppGroup"
```

# Configuring Sessions

To use the Broadcast feature, `connectToSessionAutomatically` must be set to _false_ and the session must connect later using a manual call such as `connectSession()` or `broadcastSession()`.

* **Objective-C**

```objective-c
RescueSession.sharedInstance.connectToSessionAutomatically = NO;
```

* **Swift**

```swift
RescueSession.sharedInstance.connectToSessionAutomatically = false
```

# Implementing Session Callbacks

Implement the following method to receive when the session is ready to use. Tell the SDK to prepare the session for the broadcast extension.

**Important**: Your app is not connected to the Rescue Technician Console and you can not use chat, camera streaming or display streaming functionality. Only your extension will be able to connect to the Rescue Technician Console.

* **Objective-C**

```objective-c
(void) rescueSessionReady {    
    [RescueSession.sharedInstance broadcastSession];
}
```

* **Swift**

```swift
func rescueSessionReady() {
    RescueSession.sharedInstance.broadcastSession() 
}
```

# Ask the user to start your Broadcast extension

### iOS 11

You can not initiate a screen recording on the user's device. The user must do this manually from the iOS Control Center. To add Screen Recording to the Control Center:

1. Navigate to **Settings > Control Center** and tap **Customize Controls**.
2. Select **Screen Recording**.

To use your extension the user must open the **Control Center** by swiping up from the bottom edge of the screen (from top right to bottom on devices without home button), and 3D touch/long press the **Screen Recording** icon then selects your extension from the list and tap **Start Broadcast**.

### iOS 12.2 or higher

Embed the Screen Recording button to your app. To do so add a `RPSystemBroadcastPickerView` to your app and set your extension as the preferred extension

* **Objective-C**

```objective-c
systemBroadcastPickerView.preferredExtension = @“your.extension.bundle.identifier”;
```

* **Swift**

```swift
systemBroadcastPickerView.preferredExtension = “your.extension.bundle.identifier”
```

**Important**: There is known bug in iOS 13.0.x versions that prevent this in-app button to work correctly. Please do not use this method running your app in these versions.

# Configure Project Settings

**Note**: If you are not using CocoaPods, you have to link the `RescueBroadcast.framework` to your extension (**Link frameworks and libraries**) and set the **framework search path** for this target [just like in your app](https://github.com/LogmeinRescue/iOS-SDK/wiki/First-Steps#option-two-manually-import-the-sdk-frameworks).

The following must be included to the Embedded Binaries list

* RescueCore.framework
* RescueBroadcast.framework
* "YourExtension".appex

# SampleHandler class

The extension contains a SampleHandler class with function stubs conforming to the `RPBroadcastSampleHandler` protocol. You must modify the `RPBroadcastSampleHandler` file for the broadcast SDK to work.

1. Import the RescueBroadcast framework

    * **Objective-C**

    ```objective-c
    #import <RescueBroadcast/RescueBroadcast-Swift.h>
    ```

    * **Swift**

    ```swift
    import RescueBroadcast
    ```

2. Create a broadcast session object and set the app group identifier. You must use the same app group identifier as above.

    * **Objective-C**

    ```objective-c
    RescueBroadcastSession *session = [[RescueBroadcastSession alloc] initWithAppGroup:@"YourAppGroup"];
    ```

    * **Swift**

    ```swift
    let session = RescueBroadcastSession(appGroup: "YourAppGroup")
    ```

3. Connect the Rescue SDK session in the `broadcastStarted(withSetupInfo:)` function

    * **Objective-C**

    ```objective-c
    [session connectSession];
    ```

    * **Swift**

    ```swift
    session.connectSession()
    ```
4. Pass the video sample buffer to the Rescue SDK in the `processSampleBuffer(_:with:)` function

    * **Objective-C**

    ```objective-c
    if (sampleBufferType == RPSampleBufferTypeVideo) {
        [session processVideoSampleBuffer:sampleBuffer]; 
    }
    ```

    * **Swift**

    ```swift
    if sampleBufferType == .video {
        session.processVideoSampleBuffer(sampleBuffer)
    }
    ```

5. Disconnect the Rescue SDK session in the `broadcastFinished()` function

    * **Objective-C**

    ```objective-c
    [session disconnectSession];
    ```

    * **Swift**

    ```swift
    session.disconnectSession()
    ```