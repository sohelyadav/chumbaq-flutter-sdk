# chumbaq_example

A sample app that uses the `chumbaq` plugin: SDK setup, identify, events,
push token registration and in-app messages.

Point it at your Chumbaq project:

```sh
flutter run \
  --dart-define=CHUMBAQ_BASE_URL=https://your-chumbaq-host \
  --dart-define=CHUMBAQ_API_KEY=<SDK key> \
  --dart-define=CHUMBAQ_PROJECT_ID=<project id>
```

See "Running the example app" in the
[package README](https://github.com/sohelyadav/chumbaq-flutter-sdk#running-the-example-app)
for push setup.
