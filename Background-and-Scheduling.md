Scheduling and Background Service, it's better to understand this topic in the Native Form first (Android / Swift) since this topic is kind of advanced.

## Notification
In Flutter, you can use the [flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications) package to display the notification both in Ios and Android. But here's some setup that you've must do before using this package:

### Android
Add these into `AndroidManifest.xml`
```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
<uses-permission android:name="android.permission.VIBRATE" />
<uses-permission android:name="android.permission.WAKE_LOCK"/>
<!-- For apps with targetSDK=31 (Android 12) -->
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
```
As for the Android itself, you `should` put the `icon` within `drawable` (as for rule, you can put the `app_icon.png` folders and be passed in the `AndroidInitializationSettings` method. Here's the initialization method.
```dart
import 'package:flutter_local_notifications/flutter_local_notifications.dart';

class NotificationService {
  final FlutterLocalNotificationsPlugin flutterLocalNotificationsPlugin =
      FlutterLocalNotificationsPlugin();

  Future<void> initialize() async {
    const AndroidInitializationSettings initializationSettingsAndroid =
        AndroidInitializationSettings('app_icon');

    final InitializationSettings initializationSettings =
        InitializationSettings(
      android: initializationSettingsAndroid,
      iOS: DarwinInitializationSettings(),
    );

    await flutterLocalNotificationsPlugin.initialize(
      initializationSettings,
      onDidReceiveNotificationResponse: onSelectNotification,
    );
  }

  void onSelectNotification(NotificationResponse response) {
    // Handle notification tapped logic here
    print('Notification clicked with payload: ${response.payload}');
  }

  Future<void> showNotification({required int id, required String title, required String body}) async {
    const AndroidNotificationDetails androidPlatformChannelSpecifics =
        AndroidNotificationDetails(
      'your_channel_id', // Channel ID
      'your_channel_name', // Channel Name
      importance: Importance.max,
      priority: Priority.high,
    );
    
    const NotificationDetails platformChannelSpecifics =
        NotificationDetails(android: androidPlatformChannelSpecific, iOS: DarwinNotificationDetails());

    await flutterLocalNotificationsPlugin.show(
      id, // Notification ID
      title, // Title
      body, // Body
      platformChannelSpecifics,
      payload: 'Custom Payload', // You can pass a custom payload here
    );
  }
}
```
lastly, since notification in android are enabled by default (or needs some request permission for Android 13+ and in iOS), you should initialize the `NotificationService` and asking the permission inside the `initState()` for the first time .
```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Initialize AlarmManager and the NotificationService
  await BackgroundService.initializeService();
  NotificationService notificationService = NotificationService();
  await notificationService.initialize();

  runApp(MyApp(notificationService: notificationService));
}

...

class HomePage extends StatefulWidget {
  final NotificationService notificationService;

  const HomePage({Key? key, required this.notificationService}) : super(key: key);

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  @override
  void initState() {
    super.initState();
    _requestPermissions();
  }

  Future<void> _requestPermissions() async {
    final FlutterLocalNotificationsPlugin flutterLocalNotificationsPlugin =
        FlutterLocalNotificationsPlugin();

    // For Android, permissions are automatically granted
    if (await flutterLocalNotificationsPlugin
        .resolvePlatformSpecificImplementation<
            IOSFlutterLocalNotificationsPlugin>()
        ?.requestPermissions(
          alert: true,
          badge: true,
          sound: true,
        ) ??
        false) {
      print('Permissions granted');
    }
  }

  void _showNotification() {
    widget.notificationService.showNotification(
      id: 0,
      title: 'Hello Flutter!',
      body: 'This is a sample notification.',
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Notification Example')),
      body: Center(
        child: ElevatedButton(
          onPressed: _showNotification,
          child: Text('Show Notification'),
        ),
      ),
    );
  }
}
```
Lastly, you can use some `BehaviourSubject()` from `rxdart` for listening the click notification and use that `payload` to navigate, but u should look at my to understand it better [here](https://chatgpt.com/share/66e6cf11-2598-800c-be69-e4917da83d50)

## Alarm Manager
One way to utilize the Notification with perfect is the usage of the Alarm Manager, in flutter there's a lot of this, but mostly are run on Android version only (also we'll work with the [android_alarm_manager_plus](https://pub.dev/packages/android_alarm_manager_plus))