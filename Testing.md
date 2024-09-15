One way to make sure the quality of your code

## Unit Testing
This is the most basic one yet faster one, which we are going to test one method each time. we can use the `test` package which are defined by default and we also got the test folders for the project itself.

Notes: in Flutter testing, we do use this scenario **AAA (Arrange-Act-Assert)** 
- Arrange -> where we setup the object which we will be testing on
```dart
var doneModuleProvider = DoneModuleProvider();
var testModuleName = 'Test Module';
```
- Act -> Doing some act (calling the method)
```dart
doneModuleProvider.complete(testModuleName);
```
- Assert -> verify the value
```dart
var result = doneModuleProvider.doneModuleList.contains(testModuleName);
expect(result, true);
```

Here's one simplest unit test to check the todos app
```dart
void main() {
  test('should contain new item when module completed', () {
    // arrange
    var doneModuleProvider = DoneModuleProvider();
    var testModuleName = 'Test Module';
    // act
    doneModuleProvider.complete(testModuleName);
    // assert
    var result = doneModuleProvider.doneModuleList.contains(testModuleName);
    expect(result, true);
  });
}
```

## Widget Testing
Widget testing are still located within the test folders (one step higher than unit test). but the principle are still the same, we still applied the **AAA** principle

- Assert
First we create the widget that we're going to test
```dart
Widget createHomeScreen() => ChangeNotifierProvider<DoneModuleProvider>(
      create: (context) => DoneModuleProvider(),
      child: MaterialApp(
        home: ModulePage(),
      ),
    );
```
Next, we're going to make a group for categorized this testing
```dart
void main() {
  group('Module List Page Widget Test', () {
 
  });
}
```

-> Act + Assert, we're going to perform some calling of testing and assertation here inside the `group()`
```dart
testWidgets('Testing if ListView shows up', (WidgetTester tester) async {
  await tester.pumpWidget(createHomeScreen());
  expect(find.byType(ListView), findsOneWidget);
});
```
Look that we're using the `testWidgets` method instead of the `test` widget. It takes the `WidgetTester` object and use the `pumpWidget()` method to render the UI and then doing the assertation.

Let's doing one more test, this time test a functionality of a button, we use the
```dart
testWidgets('Test Done Button', (tester) async {
  // Me-render widget
  await tester.pumpWidget(createHomeScreen());
  // Mencari ElevatedButton pertama kemudian melakukan gestur tap
  await tester.tap(find.byType(ElevatedButton).first);
  // Rebuild tampilan karena perubahan state
  await tester.pumpAndSettle();
  // Verifikasi apakah ditemukan 2 ikon done (Termasuk ikon done yang berada di AppBar)
  expect(find.byIcon(Icons.done), findsNWidgets(2));
});
```
There are some ref about this widget testing in the Flutter cookbook here [[1]](https://docs.flutter.dev/cookbook/testing/widget/introduction), [[2]](https://flutter.dev/docs/cookbook/testing/widget/finders), [[3]](https://flutter.dev/docs/cookbook/testing/widget/tap-drag)

## Integration Testing
This is the more advanced one, we are using the [integration_test](https://github.com/flutter/flutter/tree/main/packages/integration_test) package library for this part, and create a new folders called `integration_test`

This type of testing require a physical devices / emulator since this kind of testing perform the necessary process in real life. 

One interesting note about this testing, is that it requires the core component of the widget that will undergo the testing to have some sort of `Key` to specify the components. For this kind of to-dos app, we do have list contain name of some dicoding courses, we will use the name of each course for the key and another key to go to the done page
```dart
// ModuleTile.dart
return ListTile(
      title: Text(moduleName),
      trailing: isDone
          ? Icon(Icons.done)
          : ElevatedButton(
              key: Key(moduleName),
              child: Text('Done'),
              onPressed: onClick,
            ),
    );
```
```dart
// HomeScreen.dart
return Scaffold(
   appBar: AppBar(
   title: Text('Memulai Pemrograman Dengan Dart'),
   actions: <Widget>[
      IconButton(
      key: Key('done_page_button'),
      icon: Icon(Icons.done),
      onPressed: () {...},
      ),
   ],
   ...
   ),
)
```
Now we can start the testing stuff, first we defind the environment first, it's similar with widget testing one, where we create a group within the `main()` testing method and initialize the flutter binding
```dart
void main() {
  group('Testing App', () {
    final binding = IntegrationTestWidgetsFlutterBinding.ensureInitialized();
    // write yout test here
  });
}
```
Now, we will perform the testing. One example is to test by clicking some module and go to the done screen and check how many widget are there
```dart
    import 'package:dicodingacademy/main.dart' as app;

    ...

    testWidgets("Done module test", (tester) async {
      // Render the UI
      app.main();
      await tester.pumpAndSettle();
      
      // Make some keys for performing the click testing
      final keys = [
        'Modul 1 - Pengenalan Dart',
        'Modul 2 - Memulai Pemrograman dengan Dart',
        'Modul 3 - Dart Fundamental',
      ];

      // Click done for every list
      for (var key in keys) {
        await tester.tap(find.byKey(Key(key)));
      }

      // Tap the done App bar button
      await tester.tap(find.byKey(const Key("done_page_button")));

      // Check the list and match the first Item
      final listFinder = find.byType(ListView);
      final firstItem = find.text("Modul 1 - Pengenalan Dart");

      await tester.scrollUntilVisible(listFinder, 5000);
      expect(firstItem, findsOneWidget);


    });
```
You also can test the performance with the [flutter_driver](https://api.flutter.dev/flutter/flutter_driver/flutter_driver-library.html), but I will cover those topic
 