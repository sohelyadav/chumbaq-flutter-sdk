# Chumbaq Flutter SDK

The open-source OneSignal alternative for Flutter. Send push notifications and
in-app messages to your Android and iOS users from the Chumbaq dashboard, on
[chumbaq.com](https://chumbaq.com) or on your own server.

What works today: Android push sent from the dashboard, and in-app messages.
iOS push is built into the SDK, but sending to iOS from the dashboard has not
yet been checked on a real iPhone.

The hosted service is free up to 2,500 monthly active users.
[Sign up](https://app.chumbaq.com/register), or self-host
[Chumbaq](https://github.com/sohelyadav/chumbaq-platform) (AGPL).

## First push in 10 minutes

For a Flutter app that has never used Chumbaq. Android is the full path today;
sending to iOS from the dashboard is coming.

**1. Create a project.** In the Chumbaq dashboard, create a project and copy
its project ID and its SDK (project API) key.

**2. Add the package and Firebase.**

```sh
flutter pub add chumbaq
```

- Android: add your app to a Firebase project, put its `google-services.json`
  in `android/app/`, and apply the `com.google.gms.google-services` Gradle
  plugin. Upload that Firebase project's service account key in the Chumbaq
  dashboard under Push Notifications → Settings.
- iOS: add the Push Notifications capability in Xcode and follow
  [iOS setup](#ios-setup) (Swift Package Manager, APNs token).

**3. Initialise the SDK and push.**

```dart
await Chumbaq.instance.init(ChumbaqConfig.builder(
  baseUrl: 'https://your-chumbaq-host',
  apiKey: '<SDK key>',
  projectId: '<project id>',
).build());
await ChumbaqPush.instance.init(); // Android: fetches and registers the FCM token
```

The SDK does not ask for notification permission; your app does. On Android
13+ declare `android.permission.POST_NOTIFICATIONS` in the manifest and
request it at runtime, as `example/android/app/src/main/kotlin/com/chumbaq/chumbaq_example/MainActivity.kt`
does. `await ChumbaqPush.instance.isRegistered` turns `true` once the token
has reached Chumbaq.

**4. Identify the user.** Call `Chumbaq.instance.identify` with
`externalUserId` and a `userHash` made on your server. See
[Getting started](#getting-started) for the call and how to make the hash.

**5. Send a test push.** In the dashboard, open Push Notifications → Settings
tab → Test send and send to the device. If nothing arrives, turn on [diagnostics](#diagnostics).

## Platform support

Android and iOS. The plugin pulls in the published native SDKs — from Maven
Central on Android and through Swift Package Manager on iOS — so there is
nothing to check out alongside it. iOS has one requirement; see
[iOS setup](#ios-setup).

Anything that needs the native SDK throws `UnsupportedError` on web and
desktop, with a message saying so, rather than failing quietly. Five members
answer instead of throwing, because for each of them an answer is more
useful than an exception:

| Member | Where there is no native bridge |
|---|---|
| `Chumbaq.isInitialized` | `false` |
| `ChumbaqPush.isInitialized` | `false` |
| `ChumbaqPush.isRegistered` | `false` |
| `ChumbaqBannerCarousel` | renders `SizedBox.shrink()` |
| publishing to `Chumbaq.deepLinks` | drops the event |

The first three are questions whose honest answer is "no" — making them
throw would mean wrapping every feature check in a `try`. The carousel is a
widget, and a widget cannot report an unsupported platform out of `build`
without replacing the screen with an error box. The last is best-effort by
design on every platform: it publishes only if something has already
subscribed.

Three members are Android-only even now that the rest of the plugin runs on
iOS. Each throws `UnsupportedError` there — none of them returns an empty
stream or a quiet success:

| Member | Why, and what to do on iOS |
|---|---|
| `ChumbaqPush.tokens` | APNs hands the device token to the host app's own app delegate, never to the plugin, so there is nothing to stream. Pass the token you receive to `ChumbaqPush.registerToken`. |
| `ChumbaqPush.registerMiPushToken` | Mi Push is a Xiaomi delivery channel, and Xiaomi handsets are Android handsets. |
| `ChumbaqBannerCarousel` | The widget hosts Android's native carousel view through a PlatformView. On iOS it renders `SizedBox.shrink()`; call `ChumbaqBanners.loadBanners` and build the carousel in Flutter. |

Push **engagement reporting** is pure Dart over `dart:io`, so it needs only
`Chumbaq.init` — on both platforms, and it worked on iOS before the rest of
the plugin did.

To watch any of these do nothing, turn on [diagnostics](#diagnostics).

## iOS setup

One hard requirement. It fails the build if unmet, before any of your code is
compiled.

### 1. Swift Package Manager

**The iOS plugin is a Swift package, with no podspec.** The native
[iOS SDK](https://github.com/sohelyadav/chumbaq-ios-sdk) it wraps ships as a
Swift package and has no CocoaPods spec to depend on, so a pod could not pull
it in.

Nothing to do on **Flutter 3.44 or newer**: Swift Package Manager has been
on by default since 3.44.0, including on stable, and `flutter config --list`
reporting `enable-swift-package-manager: (Not set)` means on. On an older
Flutter, or a project where it was explicitly turned off, enable it once:

```sh
flutter config --enable-swift-package-manager
```

Without it there is no iOS support at all, and the build stops with the
reason rather than a confusing `no such module 'ChumbaqCore'` later:

```
The following plugin(s) are only compatible with Swift Package Manager:
  - chumbaq
```

Minimum iOS: **14.0**, level with the native SDK. Flutter 3.47 itself
migrates host projects to a deployment target of 15.0, so in practice your
app will be on 15.

### Deep links

Two more steps, both specific to how iOS delivers links:

**1. Register your custom scheme** in `ios/Runner/Info.plist`, matching the
`customScheme` you pass to `ChumbaqConfig`. Without it iOS never hands the
URL to the app:

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLSchemes</key>
    <array><string>yourscheme</string></array>
  </dict>
</array>
```

**2. For Universal Links**, add the Associated Domains capability
(`applinks:your.chumbaq.host`) and serve the matching
`apple-app-site-association` file from that host.

The plugin registers for both the scene and the app-delegate URL callbacks,
so a `FlutterAppDelegate`-based app needs no code of its own — including for
a link that launched the app, which arrives before `Chumbaq.init` has run
and is replayed to `Chumbaq.deepLinks` once it has.

### Push

Push on iOS is APNs, and the host app owns registration:

```swift
func application(
  _ application: UIApplication,
  didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data
) {
  let hex = deviceToken.map { String(format: "%02x", $0) }.joined()
  // Hand `hex` to Dart and call ChumbaqPush.instance.registerToken(hex).
}
```

## Installation

```yaml
dependencies:
  chumbaq: ^0.2.1
```

## Getting started

```dart
final config = ChumbaqConfig.builder(
  baseUrl: 'https://your-chumbaq-host',
  apiKey: '<project API key>',
  projectId: '<project id>',
).build();

await Chumbaq.instance.init(config);

// Where a deep link should take the app.
Chumbaq.instance.deepLinks.listen((link) => router.go(link.url));

// After a fresh install, to claim the click that led to it.
final match = await Chumbaq.instance.matchDeferredDeepLink();

// Who this is, once they log in.
await Chumbaq.instance.identify(
  IdentifyParams.builder().externalUserId('u_42').userHash(hashFromYourServer).build(),
);
```

An external user id must come with a `userHash`: HMAC-SHA256 of the id under your
project's identity secret (API keys page), made on **your server**, never in the app.
Without it the server refuses the identify, so nobody holding your app's key can claim
to be one of your users.

## In-app messages

```dart
ChumbaqMessages.instance.events.listen((event) => switch (event) {
  MessageLifecycleEvent(:final eventType) => log(eventType),
  MessageButtonAction(:final button) => router.go(button.actionUrl!),
  MessageCustomEvent(:final eventName) => analytics.track(eventName),
});

await ChumbaqMessages.instance.onAppOpen();
await ChumbaqMessages.instance.onScreenView('Home');
await ChumbaqMessages.instance.onEvent('purchase');
```

The **native** SDK draws the message — all five layouts, the picture, the
theme and the buttons — so there is no Flutter widget to place. What arrives
in Dart is the stream of what happened to it.

## Push notifications

This SDK never intercepts a message. Firebase Messaging on Android, and APNs
on iOS, are the app's; the SDK reports whatever the app hands it. On iOS that
includes the device token itself — see [iOS setup](#ios-setup).

Before push works, each platform needs its own setup:

- Android: put your Firebase project's `google-services.json` in
  `android/app/` and apply the `com.google.gms.google-services` Gradle plugin.
  Without them Firebase never issues a token. Upload the same project's service
  account key in the Chumbaq dashboard under Push Notifications → Settings.
- iOS: add the Push Notifications capability in Xcode, and give your Chumbaq
  project an APNs auth key (the `.p8` file, its key id, your team id and the
  app's bundle id). The dashboard has no form for APNs yet: send them to
  `POST /push-notifications/channels/credentials` with provider `apns`.

```dart
await ChumbaqPush.instance.init();

FirebaseMessaging.onMessage.listen(
  (message) => ChumbaqPush.instance.reportNotificationReceived(message.data),
);

FirebaseMessaging.onMessageOpenedApp.listen((message) async {
  // A tap also hands back the campaign's destination, if it has one.
  final url = await ChumbaqPush.instance.reportNotificationClicked(message.data);
  if (url != null) router.go(url);
});
```

### The four engagement events

The backend accepts four, and each is a different column of a campaign's
report. Only `delivered` and `click` have an obvious moment to hook; the
other two are the app's to report, because Flutter is not what drew the
notification.

| Call | Reports | When |
|---|---|---|
| `reportNotificationReceived` | `delivered` | the device took the message |
| `reportNotificationImpression` | `impression` | the user could actually see it |
| `reportNotificationClicked` | `click` | they tapped it |
| `reportNotificationDismissed` | `dismissed` | they swiped it away |

`delivered` is not `impression`: a push that arrives while notifications are
blocked is delivered and never seen, and a click-through rate measured
against deliveries flatters the campaign. `dismissed` is the only negative
signal — without it a rejected notification looks like an ignored one.

All four take optional `metadata`, stored with the event and returned with
the campaign's report.

### Attributing an action-button tap

A button press is a click, but the campaign's report can only separate it
from a tap on the body if the button's id comes along. Pass it as
`actionId`; it is sent as `metadata.actionId`, the same key the Android SDK
uses.

```dart
final actions = ChumbaqPush.actionsFrom(message.data);

final url = await ChumbaqPush.instance.reportNotificationClicked(
  message.data,
  actionId: actions.first.id,
);
```

The returned URL is the pressed button's own `deepLinkUrl` when it has one,
and the campaign's destination otherwise.

### Token updates — Android only

```dart
ChumbaqPush.instance.tokens.listen((token) => log('new push token: $token'));
```

Emits whenever Firebase issues a new registration token. Chumbaq has already
registered it with the backend by then — the stream is for apps that need to
do something of their own with it.

On iOS this throws `UnsupportedError`. APNs gives the device token to the
host app's own
`application(_:didRegisterForRemoteNotificationsWithDeviceToken:)` and never
to the plugin, so there is nothing to stream; call
`ChumbaqPush.instance.registerToken` with what you receive.

There is no replay: a refresh is an event, so a subscriber that starts
listening afterwards sees nothing. A refresh delivered to a background
service on a cold start, before Dart exists, is registered natively but has
no stream to reach.

This rides on the plugin's own `FirebaseMessagingService` subclass, which
the plugin's manifest installs in place of the native SDK's. An app that
registers a service of its own instead should subclass
`ChumbaqFlutterMessagingService`, or forward its `onNewToken` to
`ChumbaqFlutterMessagingService.publishToken(token)`.

### Xiaomi devices — Android only

MIUI throttles background FCM hard enough that on Xiaomi handsets the vendor
channel is the one that gets delivered. The app owns the Mi Push SDK —
Chumbaq does not depend on Xiaomi's closed-source AAR — so add it to the
Android build, call `MiPushClient.registerPush`, and hand the regId over:

```dart
await ChumbaqPush.instance.registerMiPushToken(regId);
```

This is an addition, not a replacement: the backend keeps both tokens,
prefers the vendor channel, and still sends exactly one notification. A
`ChumbaqApiError` with status 400 means the deployment has no Mi Push
credentials configured.

### Rich content is handed over as data, not drawn

Flutter has no notification UI of its own, and on Android the native SDK has
already drawn the notification before Dart is running. So a campaign's
extras are surfaced as typed models for the app to do what it likes with —
attributing a tap to the button that caused it, or re-showing the same
content in a screen:

```dart
final slides  = ChumbaqPush.carouselFrom(message.data);  // List<PushCarouselSlide>
final timer   = ChumbaqPush.timerFrom(message.data);     // PushTimer?
final actions = ChumbaqPush.actionsFrom(message.data);   // List<PushAction>
final image   = ChumbaqPush.imageUrlFrom(message.data);  // String?
```

Each of them answers empty or null for a payload that carries none, or
carries one that cannot be read — malformed content costs the extras, never
the notification.

`imageUrlFrom` is null for a campaign delivered over FCM, which carries an
image field of its own that the Firebase client renders without help. It is
non-null only where the client has to attach the picture itself.

## Diagnostics

Almost nothing in this package throws at its caller. Engagement reporting
must never cost an app a notification tap, a stream whose native listener
fails to attach has to stay open, and a widget cannot throw out of `build`.
The result is that a misconfigured integration looks exactly like a working
one: calls return, streams stay open, and nothing happens.

```dart
ChumbaqDiagnostics.enabled = true;  // before Chumbaq.init
```

Turning this on makes those paths say so — which call went quiet, and
whether it was a failure or a skip. Behaviour is identical either way; it is
a debugging aid, not an error channel, and it is off by default.

Reports go to `debugPrint`. Send them somewhere else with
`ChumbaqDiagnostics.sink`. Nothing logged carries an API key, a push token
or a device fingerprint, so a report is safe to paste into an issue.

## Privacy: consent, do-not-track, deletion and export

These controls help you comply with India's DPDP Act.

### Consent and do-not-track

Consent travels with `identify`; a field you leave unset changes nothing on
the server.

```dart
await Chumbaq.instance.identify(
  IdentifyParams.builder()
      .externalUserId('u_42')
      .userHash(hashFromYourServer)
      .pushOptIn(false)   // no push to this device
      .emailOptIn(true)
      .smsOptIn(false)
      .whatsappOptIn(false)
      .doNotTrack(true)   // stop storing behavioural data from this device
      .build(),
);
```

- `pushOptIn(false)` makes every push send skip this device. Left unset, push
  is allowed and the OS notification permission governs.
- `doNotTrack(true)` stops the server storing events, sessions, location and
  campaign sources for this device. It still answers 2xx, so the native
  offline queue does not retry. It does not block messages; the channel
  opt-ins decide those.
- It covers this device only. A person-wide objection is an owner action in
  the dashboard API, and the SDK cannot lift that, or any do-not-track set from
  the dashboard, with `doNotTrack(false)`.
- Every consent change is recorded with its source.
- Known gaps: there is no dedicated consent call (a change needs another
  `identify`); the SDK keeps sending events while do-not-track is on (the
  server drops them); it does not report the notification permission as
  `pushOptIn`, and does not send `whatsappOptIn` yet.

### Deleting or exporting a user's data

There is no SDK call for this, on purpose: the API key ships inside the app,
so anyone can extract it. Have your backend call the server API with a key
created with the server-only `privacy` permission. Never put that key in an
app; SDK routes refuse it.

```sh
curl -X POST https://your-chumbaq-host/api/privacy/erasures \
  -H 'x-api-key: <privacy key>' -H 'content-type: application/json' \
  -d '{"externalUserId": "u_42"}'
```

`POST /api/privacy/exports` takes the same body and returns the user's data.
For an anonymous device, send `{"deviceFingerprint": "..."}` (from
`await Chumbaq.instance.deviceFingerprint`) instead. Records that cannot be
tied to one person are kept; the response lists them in `notErased`
(`notIncluded` for exports). After deleting a user, call
`await Chumbaq.instance.reset()` on the device so it stops sending their id.

## Running the example app

`example/` uses every part of the plugin. Point it at a Chumbaq platform with
`--dart-define`; nothing has to be edited or committed:

```sh
cd example
flutter run \
  --dart-define=CHUMBAQ_BASE_URL=http://10.0.2.2:3000 \
  --dart-define=CHUMBAQ_API_KEY=<project API key> \
  --dart-define=CHUMBAQ_PROJECT_ID=<project id>
```

`10.0.2.2` is the Android emulator's address for your machine. On a device over USB,
run `adb reverse tcp:3000 tcp:3000` and use `http://localhost:3000`. Plain HTTP is
allowed for these local addresses in Android debug builds only.

For push on Android, add an Android app with package `com.chumbaq.chumbaq_example` to
a Firebase project, put its `google-services.json` in `example/android/app/`
(gitignored), and upload that project's service account key in the Chumbaq dashboard.
Without the file the example still builds, with push turned off. Use an emulator
image with Google Play, which FCM needs. iOS push also needs an APNs key from an
Apple Developer account.

## Related SDKs

- [iOS SDK](https://github.com/sohelyadav/chumbaq-ios-sdk)
- [Android SDK](https://github.com/sohelyadav/chumbaq-android-sdk)

## License

Copyright 2026 The Chumbaq Authors.

Licensed under the [Apache License, Version 2.0](LICENSE).
