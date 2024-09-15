Scheduling and Background Service, it's better to understand this topic in the Native Form first (Android / Swift) since this topic is kind of advanced.

## Notification
In Flutter, you can use the [flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications) package to display the notification both in Ios and Android. But here's some setup that you've must do before using this package:

### Android
Add these into `AndroidManifest.xml`
```xml
