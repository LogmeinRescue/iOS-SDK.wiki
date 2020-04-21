Stream the image from the device camera to the Technician Console to allow the technician to see what the user sees using the camera. The technician can use VoIP audio to communicate with the end-user. To enable VoIP audio, both the client app and the Technician Console have to request this feature.

**Restriction**: The Rescue Technician Console does not currently support VoIP audio connection.

**Important**: You must to link and embed `LMICoreMedia.framework` to enable the camera streaming functionality if you are integrating our SDK manually, or add the `RescueSDK/LMICoreMedia` pod to your target if you are using Cocopods.

How it works:

* When a session is established using the Rescue SDK, the video stream captured by the device's camera can be shared with the technician.
* The camera streaming is initiated automatically at the beginning of the session.
* Camera streaming can be paused by the end-user, or can be frozen by the technician to suspend video streaming during the support session.
* Either participant can mute and unmute their voice recording during the support session.

Camera streaming and VoIP audio connection between your app and the Rescue Technician Console is represented in the SDK by the `RescueCamera` object. This is a singleton object that you can access with the `sharedInstance` class property.

# Enable Camera Streaming

You must enable the camera streaming functionality for the support session:

* **Objective-C**

```objective-c
[RescueCamera.sharedInstance enableWithAudio:YES];
```

* **Swift**

```swift
RescueCamera.sharedInstance.enable(withAudio: false)
```

You must state if you want to use VoIP audio connection during the session.

# Start Local Rendering

Start local streaming for the duration of the support session by providing a local render view for the camera video stream.

* **Objective-C**

```objective-c
[RescueCamera.sharedInstance startLocalStreamRenderingInView:myView];
```

* **Swift**

```swift
RescueCamera.sharedInstance.startLocalStreamRendering(in: myView)
```

# Start Streaming

Once camera streaming is enabled, create a support session to start camera streaming automatically. Streaming will continue for the entire duration of the session, no need to stop it manually.

# Stop Local Rendering

Once the support session has ended, or the session didn't start because the user navigated to another part of your app, you can stop local rendering:

* **Objective-C**

```objective-c
[RescueCamera.sharedInstance stopLocalStreamRendering];
```

* **Swift**

```swift
RescueCamera.sharedInstance.stopLocalStreamRendering()
```

# Pause/Resume Video Streaming

Pause video streaming by calling the pauseStreamingVideo method:

* **Objective-C**

```objective-c
[RescueCamera.sharedInstance pauseStreamingVideo];
```

* **Swift**

```swift
RescueCamera.sharedInstance.pauseStreamingVideo()
```

When video streaming is paused:

* The technician is notified of the fact.
* The render view in the Technician Console is blacked out.
* The render view in your app is blurred.

You can resume the video stream by calling the `resumeStreaming` method:

* **Objective-C**

```objective-c
[RescueCamera.sharedInstance resumeStreamingVideo];
```

* **Swift**

```swift
RescueCamera.sharedInstance.resumeStreamingVideo()
```

Observe the isPaused property to check the status of the stream:

* **Objective-C**

```objective-c
RescueCamera.sharedInstance.isPaused
```

* **Swift**

```swift
RescueCamera.sharedInstance.isPaused
```

Notes:
* On successfully reconnecting to an existing session that was paused when the connection was broken, the video stream starts in the paused state.
* When the technician pauses the video stream, all annotation markers are removed from screen.

# Pause/Resume Audio Streaming

Pause audio streaming by calling the `pauseStreamingAudio` method:

* **Objective-C**

```objective-c
[RescueCamera.sharedInstance pauseStreamingAudio]
```

* **Swift**

```swift
RescueCamera.sharedInstance.pauseStreamingAudio()
```

You can resume the audio stream by calling the `resumeStreamingAudio` method:

* **Objective-C**

```objective-c
[RescueCamera.sharedInstance resumeStreamingAudio]
```

* **Swift**

```swift
RescueCamera.sharedInstance.resumeStreamingAudio()
```

Observe the `isAudioRecordingMuted` property to check the status of the audio stream:

* **Objective-C**

```objective-c
RescueCamera.sharedInstance.isAudioRecordingMuted
```

* **Swift**

```swift
RescueCamera.sharedInstance.isAudioRecordingMuted
```

# Freeze Streaming

Technicians can freeze the camera stream to examine a single frame. When the image is frozen, the last frame is displayed in both your app and the Rescue Technician Console.

Observe the `isFrozen ` property to check the status of the stream:

* **Objective-C**

```objective-c
RescueCamera.sharedInstance.isFrozen
```

* **Swift**

```swift
RescueCamera.sharedInstance.isFrozen
```

When the technician unfreezes the stream, all annotation markers are removed from screen.