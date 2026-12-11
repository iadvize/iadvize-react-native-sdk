## 5.2.0 > 6.0.0

### Swift Package Manager is now required on iOS

The iOS part of the plugin is now a Swift package (`ios/Package.swift`), installed through React Native's Swift Package Manager (SPM) support. CocoaPods is no longer supported. Your app needs:

- **React Native 0.89 or higher, with SPM enabled.** SPM is the default for apps created with React Native 0.89. If your app still builds iOS with CocoaPods, migrate it first (below) or stay on plugin 5.2.0.
- **iOS 15.1 or higher**, React Native 0.89's minimum.

To move an existing app from CocoaPods to SPM, run this from the app root:

```sh
npx react-native spm add --deintegrate
```

It removes CocoaPods from the Xcode project and adds the Swift packages. Open `ios/<YourApp>.xcodeproj` from now on, not the `.xcworkspace`. Once you have checked that the app builds, delete `Podfile`, `Podfile.lock` and the `.xcworkspace`.

After a fresh clone or a `node_modules` reinstall, regenerate the packages the Xcode project points to before building with `xcodebuild`:

```sh
npx react-native spm update
```

Every native library in your app needs SPM support too. If one has none, React Native's build stops and tells you which library and how to scaffold a `Package.swift` for it.

The plugin still contains `iadvize-react-native-sdk.podspec`. React Native's CLI only detects an iOS library when it has one, so the file has to stay, but installing the plugin through CocoaPods is not supported.

### Android

- **`targetSdk` 37**, the React Native 0.89 template default.
- **Kotlin 2.3.21**, the React Native 0.89 template default.
- **Android Gradle Plugin 9.1 or higher and Kotlin 2.3 or higher**, required by the iAdvize Android SDK 3.2.2.
- The AGP 9 flags from 5.2.0 (`android.builtInKotlin=false`, `android.newDsl=false`) are still needed.

## 5.1.0 > 5.2.0

### React Native 0.87 is now required

This version moves to React Native 0.87, which raises the Android build toolchain. Your app needs:

- **React Native 0.87 or higher.** The plugin is built and tested against 0.87.1.
- **Node 22.13.0 or higher**, React Native 0.87's own floor.
- **Android Gradle Plugin 9.** Add the two transitional opt-outs React Native documents for AGP 9 to your `android/gradle.properties`, otherwise the build fails on the `kotlin-android` plugin that this plugin and much of the ecosystem still apply:

  ```properties
  android.builtInKotlin=false
  android.newDsl=false
  ```

  Both are removed in AGP 10.
- **Gradle 9.4.1 or higher**, AGP 9.2's minimum.
- **`compileSdk` 37 and Build Tools 37.0.0.** These are the React Native 0.87 template defaults, so a project generated from it needs no change.
- **JDK 17**, unchanged.
- **iOS 15.0 or higher.** The podspec previously declared 13.4, which was wrong: the native iOS SDK has required iOS 15 since 3.0.0. React Native 0.87 builds against 15.1, so a project generated from its template needs no change.
- **Android** `minSdk` stays 24 and `targetSdk` stays 36.

If you are still on React Native 0.86 or older, stay on plugin 5.1.0.

### Add to cart

Visitors can now add a recommended product to their cart from the conversation. It is opt-in: register a handler and the "Add to cart" button appears on the product cards the Shopping Assistant recommends, in place of the actions they carry otherwise.

```ts
IAdvizeSDKListeners.onAddToCartRequested(async ({ productId }) => {
  await myCart.add(productId); // throw if you could not add it
});
```

Resolve and the SDK confirms it in the conversation, so the assistant can pick the thread back up. `productId` is the identifier from your product catalog. When a product has several variants the SDK asks the visitor to pick one first and hands you the variant's identifier, not the parent's.

Three things to know:

- **The promise has to settle.** One that never does leaves the button spinning until you unregister the handler or the app reloads.
- **Do not depend on JS timers on Android, and that includes `fetch`.** The chatbox is its own activity there, so the activity hosting React Native is paused for as long as the visitor is in the conversation, and React Native stops running `setTimeout` and `setInterval` callbacks while it is. Anything waiting on one only settles once the visitor leaves the conversation, and the button spins until then.

  `fetch` is the one that catches people out: React Native polyfills it with `whatwg-fetch`, which
  resolves its promise from a `setTimeout(0)`. The HTTP request is sent and the response arrives, but
  the promise stays pending until the visitor closes the chatbox. Debounce, retry and client-side
  timeout helpers are usually timer-based too.

  `XMLHttpRequest` works, and so does anything built on it — axios included — as do promises returned
  by native modules, promise chains and microtasks. So call your cart backend with axios, or with a
  plain `XMLHttpRequest`:

  ```ts
  IAdvizeSDKListeners.onAddToCartRequested(
    ({ productId }) =>
      new Promise<void>((resolve, reject) => {
        const request = new XMLHttpRequest();
        request.open('POST', 'https://example.com/cart');
        request.onload = () =>
          request.status < 400 ? resolve() : reject(new Error(`Cart returned ${request.status}`));
        request.onerror = () => reject(new Error('Cart unreachable'));
        request.send(JSON.stringify({ productId }));
      })
  );
  ```

### TypeScript types now match what the native SDKs accept

The types were hand-written and had drifted from the native code. Three of them were wrong:

- **`ChatboxConfiguration.secondaryolor` is now `secondaryColor`.** The misspelled field never reached the native SDKs, so the secondary color was silently ignored for anyone who followed the type. Rename it in your configuration object and the color applies.
- **`activate` accepts `null` for `userId` and `gdprURL`.** Both were typed as required strings while the native SDKs already read a null `userId` as an anonymous visitor and a null `gdprURL` as GDPR consent disabled. Nothing to change if you pass real strings.
- **`ongoingConversationId()` returns an empty string on iOS when there is no ongoing conversation**, like Android already did, instead of `null`. If you were testing the result against `null`, test it against `''`.

Listener payloads are typed too: `onNewMessageReceived` gives you `{ content: string }`, `handleClickedUrl` gives you `{ uri: string }`, and so on, instead of `any`. Callbacks you already declared as `(event: any) => void` keep compiling. Same for `registerCustomData`, now `Record<string, string | number | boolean>` — the value types the native SDKs actually read, anything else was being dropped silently.

## 5.0.0 > 5.1.0

*Nothing to report*

## 4.4.6 > 5.0.0

### New `ChatboxConfiguration` APIs

This major new version includes a completely new chat interface, offering a cleaner, more intuitive
interface to your visitors. Consequently, the APIs of `ChatboxConfiguration` have evolved.

- `navigationBarBackgroundColor` is removed. The navigation bar of the Chatbox now uses the background
  color set by the system/app.
- `navigationBarMainColor` is removed. The elements in the navigation bar of the Chatbox now use the color
  set by the system/app.
- `navigationBarTitle` is renamed to `title`.
- `incomingMessageAvatarImageName` is replaced by `avatar`. The `avatar` you define is displayed
  in the navigation bar of the Chatbox, above the `title`. There is no avatar displayed next
  to incoming messages anymore.
- `incomingMessageAvatarURL` is removed. Use `avatar` instead.
- `incomingMessageBackgroundColor` is removed. Incoming messages now always have the same background
  color. It is not customizable.
- `incomingMessageTextColor` is removed. Incoming messages now always the same text color. It is not
  customizable.
- `incomingMessageBorderColor` is removed. Incoming messages cannot have borders anymore.
- `outgoingMessageBackgroundColor` is removed. Use the new `primaryColor` to customize the outgoing
  messages background color.
- `outgoingMessageTextColor` is removed. Use the new `primaryTextColor` to customize the outgoing
  messages text color.
- `outgoingMessageBorderColor` is removed. Outgoing messages cannot have borders anymore.
- `accentColor` is removed. Use the new `secondaryColor` and `secondaryTextColor` to customize the
  colors of some elements such as the Send button and other buttons displayed in the Chatbox.
- `smallerChatboxEnabled` is ignored on Android.
- `fontName` is renamed to `iosFontName`
- `fontSize` is renamed to `iosFontSize`
- `fontPath` is renamed to `androidFontPath`

### Removal of video conversations

This version removes support for video conversations. Only chat conversations are supported. As a
consequence, you do not need to specify the `ConversationChannel` anymore when creating a targeting
rule.

- `activateTargetingRule(uuid: string, conversationChannel: ConversationChannel): void` is replaced by `activateTargetingRule(uuid: string): void;`.
- `ConversationChannel` is removed.
- `ongoingConversationChannel()` is removed.

### Removal of deprecated targeting APIs

The following APIs were deprecated in previous versions. This version completely removes them.

- `registerUserNavigation()` is removed.
- `NavigationOption` is removed.

Check [4.3.3 > 4.4.0](#4.3.3->-4.4.0) below for guidance on how to replace these APIs.

## 4.4.5 > 4.4.6

*Nothing to report*

## 4.4.4 > 4.4.5

*Nothing to report*

## 4.4.3 > 4.4.4

*Nothing to report*

## 4.4.2 > 4.4.3

In your Android project, if you reference the iAdvize Android SDK repository, be sure to update the URL to the following:

```
maven { url "https://raw.githubusercontent.com/iadvize/iadvize-android-sdk/master" }
```

## 4.4.1 > 4.4.2

*Nothing to report*

## 4.4.0 > 4.4.1

*Nothing to report*

## 4.3.3 > 4.4.0

The visitor targeting workflow has been simplified.

You do not need to register the visitor navigation anymore.
Thus, the method `registerUserNavigation(navigationOption)` is now deprecated.

You now manage targeting using only these 2 methods:

- To engage the visitor, call `activateTargetingRule(targetingRule, channel)` (as you already do).
- To stop engaging the visitor, calls `deactivateTargetingRule()` (this is new).

Between these 2 calls, the iAdvize SDK automatically updates the targeting rule availability (every 30 seconds) and updates the chat button accordingly. 

If the update fails (e.g.: if there is no connection), you do not need to perform any special actions. The iAdvize SDK will try to update it again 30 seconds later.

*Activating a new rule*

```
// BEFORE
IAdvizeSDK.registerUserNavigation(NavigationOption.NEW, targetingRuleUUIDString, channel);

// AFTER: simply activate the new rule
IAdvizeSDK.activateTargetingRule(targetingRuleUUIDString, channel)
```

*Deactivating the rule*

```
// BEFORE
IAdvizeSDK.registerUserNavigation(NavigationOption.CLEAR, "", "");

// AFTER: deactivate the active rule
IAdvizeSDK.deactivateTargetingRule()
```

*Register user navigation (new screen)*

```
// BEFORE
IAdvizeSDK.registerUserNavigation(NavigationOption.KEEP, "", "");

// AFTER: Nothing to do the SDK handles it
```

## 4.3.2 > 4.3.3

*Nothing to report*

## 4.3.1 > 4.3.2

*Nothing to report*

## 4.3.0 > 4.3.1

*Nothing to report*

## 4.2.6 > 4.3.0

**Smaller Chatbox**

The Chatbox can now be presented in a compact mode, the visitor can resize the chatbox manually by dragging the toolbar.
The chatbox is automatically expanded when the keyboard opens. This compact mode can be enabled by using a flag in the `ChatboxConfiguration`:

```
const configuration: ChatboxConfiguration = {
  ...

  isSmallerChatboxEnabled: true,

  ...
};
IAdvizeSDK.setChatboxConfiguration(configuration);
```

## 4.2.5 > 4.2.6

*Nothing to report*

## 4.2.4 > 4.2.5

*Nothing to report*

## 4.2.3 > 4.2.4

**Automatic Push Notifications Handling**

Push notifications are now **automatically enabled** every time a visitor is activated using IAdvizeSDK.activate(projectId:authenticationOption:gdprOption:completion:).

  - Previously, push notifications were only enabled during the first activation. After logout, they were disabled, requiring manual re-enablement on subsequent activations.

  - Now, push notifications will automatically re-enable during every activation, regardless of whether it’s the visitor’s first or a subsequent activation.

You only need to call IAdvizeSDK.enablePushNotifications if you previously disabled them using IAdvizeSDK.disablePushNotifications.

## 4.2.2 > 4.2.3

*Nothing to report*

## 4.2.1 > 4.2.2

This versions updates several build system dependencies:

- React Native 0.75.4
- React 18.3.1
- Android SDK 35
- Kotlin 2.0
- Gradle 8.10
- Android Gradle Plugin 8.6
- iOS 18
- Xcode 16

Please note that the minimum OS requirements have evolved with this version:
- minimum Android supported version is now Android 7 (SDK 24)
- minimum iOS supported version is now 13.4

## 4.2.0 > 4.2.1

*Nothing to report*

## 4.1.5 > 4.2.0

### Debug Info

This releases adds a new `debugInfo` API that returns the status of the SDK at any given moment. This API could be used for debugging purposes, you can add the JSON string output to your log reporting tool.

```
const debugInfo = IAdvizeSDK.debugInfo();
```

```
{
  "targeting": {
    "screenId": "67BA3181-EBE2-4F05-B4F3-ECB07A62FA92",
    "activeTargetingRule": {
      "id": "D8821AD6-E0A2-4CB9-BF45-B2D8A3CF4F8D",
      "conversationChannel": "chat"
    },
    "isActiveTargetingRuleAvailable": false,
    "currentLanguage": "en"
  },
  "device": {
    "model": "iPhone",
    "osVersion": "17.5",
    "os": "iOS"
  },
  "ongoingConversation": {
    "conversationChannel": "chat",
    "conversationId": "02012815-4BDA-42EF-87DC-5C6ED317AF7F"
  },
  "chatbox": {
    "useDefaultFloatingButton": true,
    "isChatboxPresented": false
  },
  "activation": {
    "activationStatus": "activated",
    "authenticationMode": "simple",
    "projectId": "7260"
  },
  "connectivity": {
    "wifi": true,
    "isReachable": true,
    "cellular": false
  },
  "visitor": {
    "vuid": "d4a57969c7fc4e2a9380f3931fdcee3a965650eb9c6b4",
    "tokenExpiration": "2025-02-27T08:14:11Z"
  },
  "sdkVersion": "2.15.4"
}
```

### Targeting Listener failure callback

This release also adds a callback to notify the integrator about targeting rule trigger failures. This takes the form of a new callback inside the `IAdvizeSDKListeners`: 

```
IAdvizeSDKListeners.onActiveTargetingRuleAvailabilityUpdateFailed(function (eventData: any) {
  console.log('onActiveTargetingRuleAvailabilityUpdateFailed', eventData.code, "=>", eventData.message);
});
```

This will be called when triggering the targeting rule fails and give the reason of the failure when possible.
Please note that the targeting rule triggering may fail, but for standard reasons (for instance if there is no agent availabale to answer). In those cases this `onActiveTargetingRuleAvailabilityUpdateFailed` callback would not be called, only the usual `onActiveTargetingRuleAvailabilityUpdated` would be called with a `false` value for `eventData.isActiveTargetingRuleAvailable`.

> To integrate this update you will have to update your code where you want to use the `IAdvizeSDKListeners` to add this new callback.

### Error encapsulation

The iAdvize Android SDK errors are now all part of a generic `IAdvizeSDK.Error` object. This is now the type that is used in the `IAdvizeSDK.Callback` failure method (that is used as an asynchronous return for multiple APIs).

Event though this is transparent in a React Native implementation, this impacts the use of the `initiate` method that you have to call in your Android `Application` class as the callback failure signature has changed.

```
@Override
public void onCreate() {
  super.onCreate();
  SoLoader.init(this, /* native exopackage */ false);

  IAdvizeSDK.initiate(this, new IAdvizeSDK.Callback() {
    @Override
    public void onSuccess() {
        Log.v("MainApplication", "IAdvizeSDK successfully initialized");
    }

    @Override
    public void onFailure(@NonNull IAdvizeSDK.Error error) {
        Log.e("MainApplication", "Error while initializing IAdvizeSDK");
    }
  });
}
```

> To integrate this update you will have to update your main Android application class where you use the native Android `initiate` method.

## 4.1.4 > 4.1.5

*Nothing to report*

## 4.1.3 > 4.1.4

*Nothing to report*

## 4.1.2 > 4.1.3

This release adds a new LogLevel.ALL to force the logging of all possible logs of the SDK. This must be used with caution as latencies may be noticed in the hosting app, so do not use this feature without iAdvize explicit authorization for live debugging.

## 4.1.0 > 4.1.2

*Nothing to report*

## 4.0.3 > 4.1.0

*Nothing to report*

## 4.0.2 > 4.0.3

*Nothing to report*

## 4.0.1 > 4.0.2

This release adds a missing callback to the `logout` API. It now returns a `Promise<boolean>`:

```
try {
  await IAdvizeSDK.logout();
  console.log('Successfully logged out of iAdvize SDK');
} catch (e) {
  console.log('Error while logging out of iAdvize SDK');
  console.error(e);
}
```

## 4.0.0 > 4.0.1

*Nothing to report*

## 3.4.7 > 4.0.0

In previous versions the Secured Auth callback was synchronous (waiting for a direct return). This was not intended.
This version fixes it by making the flow asynchronous. Here is the updated flow:

```
// To activate Secured Auth, first set the onJWERequested listener
IAdvizeSDKListeners.onJWERequested(function (eventData: any) {
  console.log('onJWERequested' + ' ' + eventData);

  // TODO Fetch JWE from your 3rd-party auth system
});
// Activate the SDK as usual
await IAdvizeSDK.activate(projectId, '', ...);



// When the JWE is fetched, you must call this API to proceed:
IAdvizeSDK.provideJWE(jwe);
```

## 3.4.6 > 3.4.7

*Nothing to report*

## 3.4.5 > 3.4.6

*Nothing to report*

## 3.4.4 > 3.4.5

The `initiate` API now has a IAdvizeSDK.Callback as an optional argument to inform the host app if it fails.
The Android SDK is developped in Kotlin, but the ReactNative wrappers are developped in Java, that means that this optional argument,
although not necessary in Kotlin, has to be set in Java.
Thus  it is needed to specify this argument when calling the initaite method:
```
IAdvizeSDK.initiate(this, new IAdvizeSDK.Callback() {
    @Override
    public void onSuccess() {
        Log.v("MainApplication", "IAdvizeSDK successfully initialized");
    }

    @Override
    public void onFailure(@NonNull Throwable throwable) {
        Log.e("MainApplication", "Error while initializing IAdvizeSDK");
    }
});
```

Please note that before calling the callback failure method, the API will first retry once, so if the callback failure is called it 
means the API has failed twice to initiate the SDK.

## 3.4.3 > 3.4.4

In this release the Push Notification APIs has been enhanced so that you can now clear the iAdvize Push Notifications on demand.

In order to do so on Android, the SDK now provides a specific Notification Channel, where all iAdvize push notifications may be placed. That way, the SDK will automatically clear this notification channel when Chatbox is opened, and you can clear it manually by calling one of the SDK APIs.

First of all you need to create this notification channel:

```
IAdvizeSDK.createNotificationChannel();
```
This call does nothing when called on an iOS platform.

Then, when receiving a push notification, in order to display it via your usual notification library, you need to specify the notificaiton channel id retrieved via:
```
IAdvizeSDK.notificationChannelId();
```
Here as well this API does nothing on iOS (it returns an empty string).

In order to know how to specify the notification channel id when displaying the push notification, please refer to the documentation of your notification library.

On iOS the notification channel concept does not exist so nothing has to be done here for configuration.

Once this is done, the push notification coming from iAdvize will be cleared automatically when the visitor opens the Chatbox. 
If you want to clear them manually at any other time you can call this API:

```
IAdvizeSDK.clearIAdvizePushNotifications()
```

## 3.4.2 > 3.4.3

APIs were added in order for the integrator to unset the GDPR or secured auth listeners:

```
IAdvizeSDKListeners.unsetJWEProvider();
IAdvizeSDKListeners.unsetGDPRMoreInfoClickedListener();
```

## 3.4.0 > 3.4.2

*Nothing to report*

## 3.3.0 > 3.4.0

Chatbox APIs were added in order for the integrator to know when the Chatbox is opened & closed.

```
IAdvizeSDKListeners.onChatboxOpened(function (eventData: any) {
  console.log('onChatboxOpened', eventData);
});

IAdvizeSDKListeners.onChatboxClosed(function (eventData: any) {
  console.log('onChatboxClosed', eventData);
});
```

## 3.2.3 > 3.3.0

This release deprecates the ChatboxConfiguration.mainColor setting and adds new ways to customize the look and feel of the messages, both the ones from the visitor and the ones from the agent. Please review the new parameters to customize them to your liking.

This release adds a new LogLevel.NONE to disable all console logs and all logging capture. Please note that this disables iAdvize functional logs aggregation as well so debugging issues will be made harder if this mode is chosen.


## 3.2.2 > 3.2.3

The addition of the missing header in the iOS bridge should allow you to use the ReactNative SDK plugin as a static library, thus allowing you to remove the `use_frameworks!` directive from your iOS `Podfile`.

## 3.2.1 > 3.2.2

*Nothing to report*

## 3.2.0 > 3.2.1

*Nothing to report*

## 3.1.1 > 3.2.0

From this release and onward, the possibility to upload files in the conversation is based on the option
available in the Admin Chatbox Builder. To enable/disable it go to your iAdvize Administration Panel then :
> Engagement > Notifications & Chatbox > Chatbox (Customize) > Composition box (tab) > Allow the visitor to upload images and pdf

## 3.1.0 > 3.1.1

*Nothing to report*

## 3.0.3 > 3.1.0

*Nothing to report*

## 3.0.1 > 3.0.3

Before version 3.0.3 it was necessary to add a line in the ios app `Podfile` to locate the iAdvize SDK podspec: 

```
pod 'iadvize-reactnative-sdk', :path => '../node_modules/@iadvize-oss/iadvize-react-native-sdk/ios/'
```

This was because our podspec file was not located on the right repository. It is fixed now in the 3.0.3 release so this line is no longer needed as ReactNative can find it automatically, and you will have to remove it in order for the `pod install` command to work.


## 3.0.0 > 3.0.1

The Kotlin version used in the SDK was updated from `1.7.20` to `1.8.10`. You will need to update your
Kotlin version accordingly in order for your project to compile.

## 2.8.2 > 3.0.0

> *⚠️ This release brings breaking API changes.*`

#### API renaming
The API has been renamed for clarity, you will have to refactor your SDK calls accordingly:
- Iadvize => IAdvizeSDK
- IadvizeListeners => IAdvizeSDKListeners

#### GDPROption Listener

You can configure how the SDK behaves when the user taps on the `More information` button by either:

- providing an URL pointing to your GPDR policy, it will be opened on user click
- providing a listener/delegate, it will be called on user click and you can then implement your own custom behavior

> *⚠️ If your visitors have already consented to GDPR inside your application, you can activate the iAdvize SDK without the GDPR process. However, be careful to explicitly mention the iAdvize Chat part in your GDPR consent details.*

<pre class="prettyprint">
// No listener set + null URL => GDPR is disabled
await IAdvizeSDK.activate(projectId, userId, null);

// No listener set + non-null URL => GDPR is enabled, the webpage opens when user click on more info button
await IAdvizeSDK.activate(projectId, userId, "http://my.gdpr.rules.com");

// Listener set => GDPR is enabled, the listener is called when user click on more info button
IAdvizeSDKListeners.onGDPRMoreInfoClicked(function (eventData: any) {
  // Implement your own behavior
});
await IAdvizeSDK.activate(projectId, userId, null);
</pre>

> *⚠️ If you set both the listener and an URL, the listener will take the priority.*


#### Add the Secured AuthenticationOption for secured authentication process

You can choose between multiple authentication options:

- **Anonymous**, when you have an unidentified user browsing your app
- **Simple**, when you have a logged in user in your app. You must pass a unique string identifier so that the visitor will retrieve his conversation history across multiple devices and platforms
- **Secured**: use it in conjunction with your in-house authentication system. You must pass a *JWE provider* callback that will be called when an authentication is required, you will then have to call your third party authentication system for a valid JWE to provide to the SDK

<pre class="prettyprint">
// Anonymous Auth => Do not set the onJWERequested listener & set an empty userId
await IAdvizeSDK.activate(projectId, '', ...);

// Simple Auth => Do not set the onJWERequested listener & set a non-empty userId
await IAdvizeSDK.activate(projectId, "my-user-unique-id", ...);

// Secured Auth => Set the onJWERequested listener
IAdvizeSDKListeners.onJWERequested(function (eventData: any) {
  console.log('onJWERequested' + ' ' + eventData);
  var jwe = ... ;// Fetch JWE from your 3rd-party auth system
  return jwe;
});
await IAdvizeSDK.activate(projectId, '', ...);
</pre>

> *⚠️ If you set both the listener and an user id, the listener will take the priority.*

> *⚠️ For the __Simple__ authentication mode, the identifier that you pass must be __unique and non-discoverable for each different logged-in user__.*

> *⚠️ For a full understanding of how the secured authentication works in the iAdvize platform you can refer to this [Knowledge Base article](https://help.iadvize.com/hc/fr/articles/6043078724626-Messagerie-authentifi%C3%A9e-iAdvize-impl%C3%A9mentation-c%C3%B4t%C3%A9-client-web).*

#### Add Chatbox API (presentChatbox / dismissChatbox / isChatboxPresented)

You can open/close the Chatbox by calling the following methods:

<pre class="prettyprint">
IAdvizeSDK.presentChatbox()
IAdvizeSDK.dismissChatbox()
</pre>

> *⚠️ Please note that opening the Chatbox when the user is not targeted via the engagement process is not a good practice and may lead to a degraded conversation experience.*

#### Add notification API (isIAdvizePushNotification)

As the SDK notifications are caught in the same place than your app other notifications, you first have to distinguish if the received notification comes from iAdvize or not. This can be done using:

<pre class="prettyprint">
function handleNotification(remoteMessage: any) {
  console.log('handling notification', JSON.stringify(remoteMessage));
  var isIAdvizeSDKNotification = IAdvizeSDK.isIAdvizePushNotification(remoteMessage.data)
}
</pre>

#### Add Custom Data API (registerCustomData) to save visitor custom data

The iAdvize Messenger SDK allows you to save data related to the visitor conversation:

<pre class="prettyprint">
var customData = {
  "Test": "Test",
  "Test2": false,
  "Test3": 2.5,
  "Test4": 3
};
IAdvizeSDK.registerCustomData(customData);
</pre>

> *⚠️ As those data are related to the conversation they cannot be sent if there is no ongoing conversation. Custom data registered before the start of a conversation are stored and the SDK automatically tries to send them when the conversation starts.*

The visitor data you registered are displayed in the iAdvize Operator Desk in the conversation sidebar, in a tab labelled  `Custom data`:

### Integration documentation

Please refer to our up-to-date public integration documentation if needed, it contains code snippets
for each feature of the SDK:
https://developers.iadvize.com/documentation/mobile-sdk
