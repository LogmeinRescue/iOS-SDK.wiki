The visual contents of the app can be shared with the technician during a session.

How it works:

The display streaming between your app and the Rescue Technician Console is represented by a `RescueDisplay` object. This is a singleton object that you can access with the `sharedInstance` class property.

# Enable Display Streaming

You must enable the display streaming functionality for the support session:

* **Objective-C**

```objective-c
[RescueDisplay.sharedInstance enable];
```

* **Swift**

```swift
RescueDisplay.sharedInstance.enable()
```

# Display Streaming Modes

Set the `mode` property on the `RescueDisplay` object to determine what to share from your view hierarchy.

There are 3 options:

1. `RescueDisplayModeDisabled`
2. `RescueDisplayModeAppScreen`
3. `RescueDisplayModeRootView`

### Disable Display Streaming

Disable display streaming by setting the following mode property:

* **Objective-C**

```objective-c
RescueDisplay.sharedInstance.mode = RescueDisplayModeDisabled;
```

* **Swift**

```swift
RescueDisplay.sharedInstance.mode = .disabled
```

If disabled, your technician will not be able to initiate display streaming.

### Stream the Entire Screen

Share the your app's entire screen by setting the following mode property:

* **Objective-C**

```objective-c
RescueDisplay.sharedInstance.mode = RescueDisplayModeAppScreen;
```

* **Swift**

```swift
RescueDisplay.sharedInstance.mode = .appScreen
```

**Remember**: Only your app's screen is shared, other apps and system elements, such as the status bar are never visible to the technician.

### Share the Root View Only

Set the root view in your app's view hierarchy to share only certain elements of the screen:

* **Objective-C**

```objective-c
RescueDisplay.sharedInstance.mode = RescueDisplayModeRootView;
RescueDisplay.sharedInstance.rootView = yourViewToStream;
```

* **Swift**

```swift
RescueDisplay.sharedInstance.mode = .rootView
RescueDisplay.sharedInstance.rootView = yourViewToStream
```

**Note**: Annotation is not supported in `RescueDisplayModeRootView` mode.

# Hide Specific Views

Hiding views is useful to prevent the technician from seeing sensitive information, such as passwords, credit card numbers or personal information. You can block specific views from being shared in two ways by blanking out the view when the view hierarchy is rendered.

### Via the `hiddenViews` property

Set the `hiddenViews` property on the `RescueDisplay` object:

* **Objective-C**

```objective-c
RescueDisplay.sharedInstance.hiddenViews = [NSMutableSet setWithObjects:view1, view2, nil];
```

* **Swift**

```swift
RescueDisplay.sharedInstance.hiddenViews = [view1, view2]
```

### Via the `setView ` method

Set the visibility of individual views with the `setView:hidden` method on the `RescueDisplay` object:

* **Objective-C**

```objective-c
[RescueDisplay.sharedInstance setView:view1 hidden:YES];
[RescueDisplay.sharedInstance setView:view2 hidden:NO];
```

* **Swift**

```swift
RescueDisplay.sharedInstance.setView(view1, hidden: true)
RescueDisplay.sharedInstance.setView(view2, hidden: false)
```

# Hide Password Fields in Web Views

### Display Streaming Callbacks

1. Adopt the RescueDisplayDelegate protocol to get notified when display streaming is started or stopped:

    * **Objective-C**

    ```objective-c
    @interface YourViewController <RescueDisplayDelegate>
    ```

    * **Swift**

    ```swift
    extension YourViewController: RescueDisplayDelegate { ... }
    ```

2. Register the display streaming delegate to get callbacks:

    * **Objective-C**

    ```objective-c
    RescueDisplay.sharedInstance.delegate = self;
    ```

    * **Swift**

    ```swift
    RescueDisplay.sharedInstance.delegate = self
    ```

3. Get notified when display streaming is started or stopped:

   **Started**

    * **Objective-C**

    ```objective-c
    - (void)rescueDisplayStreamingDidStart {
        // react to display streaming started
    }
    ```

    * **Swift**

    ```swift
    public override func rescueDisplayStreamingDidStart() {
        // react to display streaming started
    } 
    ```

   **Stopped**

    * **Objective-C**

    ```objective-c
    - (void) rescueDisplayStreamingDidStop {
        // react to display streaming stopped
    }
    ```

    * **Swift**

    ```swift
    public override func rescueDisplayStreamingDidStop() {
        // react to display streaming stopped
    } 
    ```

4. If no root view is provided or the root view has been deallocated, you are going to be prompted to set the root view:

    * **Objective-C**

    ```objective-c
    - (UIView *)rescueDisplayRequestViewToSendToTechnician{
        return myView;
    }
    ```

    * **Swift**

    ```swift
    public override func rescueDisplayRequestViewToSendToTechnician() -> UIView {
        return myView
    }
    ```

    **Important**: If you do not implement `RescueDisplayRequestViewToSendToTechnician` or your code returns a null value, display streaming defaults to your app's root view.

# Annotations

The Whiteboard and Laser pointer tools provide ways for technicians to aid users visually.

Both tools are enabled by default, but whiteboard or both **can be disabled before the session is started** by setting the appropriate properties of the `RescueDisplay` object:

* **Objective-C**

```objective-c
RescueDisplay.sharedInstance.disableLaserPointer = YES;
RescueDisplay.sharedInstance.disableWhiteboard = NO;
```

* **Swift**

```swift
RescueDisplay.sharedInstance.disableLaserPointer = true
RescueDisplay.sharedInstance.disableWhiteboard = false
```

### Whiteboard

The Whiteboard feature allows technicians to annotate the user's screen.

**Note**: Drawings are only visible when your app is in the foreground.

### Laser Pointer

The Laser Pointer feature allows technicians to point to certain elements on the user's screen.

**Note**: The pointer is only visible when your app is in the foreground.