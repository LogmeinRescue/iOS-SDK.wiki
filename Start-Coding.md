# Authenticate your app

You must provide your API key by setting the `apiKey` property on the session object before you can initiate a support session.

* **Objective-C**

```objective-c
[RescueSession sharedInstance].apiKey = @"your api key";
```

* **Swift**

```swift
RescueSession.sharedInstance.apiKey = "your api key"
```

**Where can I create an API key?** [Follow these steps](https://github.com/LogmeinRescue/iOS-SDK/wiki/First-Steps#step-four-generate-an-api-key) to generate a key and ensure that it is enabled in the Administration Center.

# Configure a Session

The connection between your application and the Rescue Technician Console is represented in the SDK by a `RescueSession` object. This is a singleton object that you can access by calling the `sharedInstance` class method.

## Creating a New Session

Initiate a session by setting up the `sessionStartParameters` property on the session object with either of the following parameters.

**Remember:** You can find channel parameters in the Administration Center under **Organization > Technicians > Channels**.

### Channel ID

* **Objective-C**

```objective-c
[[RescueSession sharedInstance].sessionStartParameters startWithChannelId:@"123456789"];
```

* **Swift**

```swift
RescueSession.sharedInstance.sessionStartParameters.start(withChannelId: "123456789")
```

### Channel Name and a Company ID

* **Objective-C**

```objective-c
[[RescueSession sharedInstance].sessionStartParameters startWithCompanyId:@"123456789" andChannelName:@"MyChannel"];
```

* **Swift**

```swift
RescueSession.sharedInstance.sessionStartParameters.start(withCompanyId: "123456789", andChannelName: "MyChannel")
```

### Using a PIN Code

This option requires that the technician generate a six-digit PIN Code and share it with the customer. Before the session starts, your app must prompt the user to enter the code, which you can pass as the `startWithPinCode` parameter. For details about generating PIN Codes, see the [Technician Console User Guide](https://secure.logmeinrescue.com/welcome/documents/pdfs/rescue_tech_console_userguide.pdf).

* **Objective-C**

```objective-c
[[RescueSession sharedInstance].sessionStartParameters startWithPinCode:@"123456"];
```

* **Swift**

```swift
RescueSession.sharedInstance.sessionStartParameters.start(withPinCode: "123456")
```

**Note:** When using a channel-based approach, it is recommended to obtain your specific Channel ID(s) or Channel Name/CompanyID pair(s) from your backend server instead of hard-coding them to your app's source code. This approach allows you to change your channel configuration without updating your app.

## Continuing an Existing Session

Under certain circumstances a session may not close properly:

* Your app has been terminated by the system
* Your app has been terminated by the user
* Your app has crashed
* Internet connection was lost and the app has been restarted

Continue a session by setting up the `sessionStartParameters` property on the session object:

* **Objective-C**

```objective-c
[[RescueSession sharedInstance].sessionStartParameters continueSession];
```

* **Swift**

```swift
RescueSession.sharedInstance.continueSession()
```

The `continueSession` returns a _BOOL_-type value:
* **YES**: An unclosed session can be continued as the `sessionStartParameters` property holds a valid configuration
* **NO**: No unclosed sessions are available, the session cannot be continued

# Session Callbacks

The SDK employs the _delegate_ pattern to notify your app about status updates and errors. Your listener must conform to the `RescueSessionDelegate` protocol to get callbacks.

* **Objective-C**

```objective-c
@interface YourViewController <RescueSessionDelegate>
```

* **Swift**

```swift
class YourViewController: RescueSessionDelegate { ... }
```

1. Implement the following method to receive errors during sessions:

    * **Objective-C**
    
    ```objective-c
    @interface YourViewController <RescueSessionDelegate>
    ```
    
    * **Swift**
    
    ```swift
    class YourViewController: RescueSessionDelegate { ... }
    ```

    **Optional**: To be able to react to session state changes, you also need to implement the following method:

    * **Objective-C**
    
    ```objective-c
    - (void)rescueSessionStatusDidChange:(RescueSessionStatus)status {
        //react to session status change
    }
    ```
    
    * **Swift**
    
    ```swift
    func rescueSessionStatusDidChange(_ status: RescueSessionStatus) {
        //react to session status change
    }
    ```

2. Register your session delegate to receive callbacks:

    * **Objective-C**
    
    ```objective-c
    [RescueSession sharedInstance].delegate = self;
    ```
    
    * **Swift**
    
    ```swift
    RescueSession.sharedInstance.delegate = self
    ```

# Start a Session

Call the `startSession` method on the session object once the `sessionStartParameters` property is set up:

* **Objective-C**

```objective-c
[[RescueSession sharedInstance] startSession];
```

* **Swift**

```swift
RescueSession.sharedInstance.startSession()
```

# Stop a Session

Call the `endSession ` method on the session object:

* **Objective-C**

```objective-c
[[RescueSession sharedInstance] endSession];
```

* **Swift**

```swift
RescueSession.sharedInstance.endSession()
```