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
Look that we're using the `testWidgets` method instead of the `test` widget



