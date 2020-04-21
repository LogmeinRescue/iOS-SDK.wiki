## What platforms are supported?

The In-App Support SDK is available for iOS and [Android](https://secure.logmeinrescue.com/welcome/webhelp/webhelp.aspx?id=android_sdk).

## Where can I get help if I'm stuck?

Take a peek at our [reference implementation](https://github.com/LogmeinRescue/iOS-SDK/wiki/Sample-Apps), or contact your support representative.

## I cannot instantiate sessions. What do I do?

| Problem | Action/Workaround |
| ------- | ------- |
| You did not provide your app's API key. | See the [Start Coding](https://github.com/LogmeinRescue/iOS-SDK/wiki/Start-Coding) section on initiating sessions. |
| You provided the API key, but the session fails to start. | <ul><li>The key belongs to another app.</li><li>The key is not valid.</li><li>The key and the channel ID does not belong to the same company.</li><li>They key is disabled.</li></ul>Check your key in the Administration Center by following [these steps](https://github.com/LogmeinRescue/iOS-SDK/wiki/First-Steps#step-four-generate-an-api-key). |
| The SDK is not configured properly. | See [First Steps](https://github.com/LogmeinRescue/iOS-SDK/wiki/First-Steps) for setting up the SDK. |

## How do I create and manage API keys?

The SDK uses an API key to authenticate your app with Rescue. You must [generate an API key](https://github.com/LogmeinRescue/iOS-SDK/wiki/First-Steps#step-four-generate-an-api-key) for your app and ensure that it is enabled in the Administration Center to be able to use the SDK's services.

## Do I need to configure the Administration Center?

You must [generate an API key](https://github.com/LogmeinRescue/iOS-SDK/wiki/First-Steps#step-four-generate-an-api-key) for your app in the Administration Center. Certain functionalities may also be affected by your channel and technician configuration.

## Camera streaming is not working. What do I do?

For camera streaming you need `LMICoreMedia.framework`. Check the size of this framework. If there is no binary in the folder or the size of the binary is just a few bytes, there is a problem with your method getting the SDK.

1. GitHub does not include files from git-lfs in the archived file, so if you downloaded the released .zip or .tar file, the binary is missing.
2. If you did not install git-lfs, git cannot download the large file, so the binary is missing.

Make sure you have git-lfs installed, and use cocoapods or git clone to get the release. Unfortunately git-lfs servers have limited bandwidth, downloading from git-lfs could take a long time (cloning can take several minutes, do not terminate the process).