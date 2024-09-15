Since the Flutter implement the Declarative UI paradigm, which means that the flutter will re-create and re-build it's own widget tree if there's exist a change in state (such as Edit Text). For this context, we're going to use the `setState` and `Provider` to handle the state management.

## SetState
The implementation of the setState are probably similar with the State in the `Jetpack Compose` where you probably will put the state on the parent root (`State hoisting`), so there's one source of state that can be shared across it's children's widget. This is pain to understand, but basically in the `StatefulWidget`, you want to have some things to consider.

- StatefulWidget Class (Immutable Data):
Store any static, immutable data that won't change during the widget’s lifecycle (e.g., String id, int userId, configuration values).
Pass lists and objects from parents as final in the constructor to ensure immutability of the reference. 

- State Class (Mutable Data):
Store mutable state that will change during the widget’s lifecycle (e.g., contents of the list, user input, UI controls).
Use setState() to trigger UI updates when the state changes.

One example is to have some sort of `HomeScreen`, where you will have a list that shared across of this child widget, you'll probably passed this list into some StatefulWidget and have that widget to modify the list (by adding / removing) the item inside the `State class`. and you'll probably passed the list to another screen, since the list comes from the single source (Home screen), the data should be the same.

## Provider
You can use the [provider](https://pub.dev/packages/provider) to have some dedicated state manager (more alike `ViewModel` in Android) that you can call it, one example is this
```dart
class DoneModuleProvider extends ChangeNotifier {
  final List<String> _doneModuleList = [];
 
  List<String> get doneModuleList => _doneModuleList;
 
  void complete(String moduleName) {
    _doneModuleList.add(moduleName);
    notifyListeners();
  }
}
``` 
As you can see, we use the `setter-getter` implementation of making the `MutableList` to be private and get the list using the `get` operator for displaying to list to the screen.

To use the Provider within screen, we need to put the `ChangeNotifierProvider` widget inside of the Widget that we're going to use the provider with
```dart
// main.dart
 @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (context) => DoneModuleProvider(),
      child: MaterialApp(
        home: const ModulePage(),
      ),
    );
```
Hence then, you can use the `Consumer` widget inside the list that you are going to use the state with
```dart
        return Consumer<DoneModuleProvider>(
          builder: (context, DoneModuleProvider data, widget) {
            return ModuleTile(
              moduleName: _moduleList[index],
              isDone: data.doneModuleList.contains(_moduleList[index]),
              onClick: () {
                data.complete(_moduleList[index]);
              },
            );
          },
        );
```
You also want to get the state directly without needing to rebuild the widget like the `Consumer<Provider>`, you can use the `Provider.of<context>` like this
```dart
    final doneModuleList =
        Provider.of<DoneModuleProvider>(context, listen: false).doneModuleList;
```
as for the Rule of thumb When to Use Which:
- Use Provider.of(context, listen: false) when:
You want to access the provider's state or call a method without rebuilding the widget (e.g., adding a new to-do or calling a method in response to user input).

- Use Provider.of(context, listen: true) when:
You want the whole widget to rebuild when the provider’s state changes.

- Use Consumer<Provider> when:
You want fine-grained control over what gets rebuilt. It’s perfect for rebuilding a small part of the UI (like a single widget or subtree) when the provider’s state changes.

Best Practices:
- Use Provider.of(context, listen: false) when performing actions (e.g., submitting data) without needing to rebuild.
- Use Consumer for better performance in large widget trees by limiting the rebuild scope to just the widget tree you wrap inside Consumer.

## MultiProvider
MultiProvider is used when you need to provide multiple providers (not just ChangeNotifierProvider but any provider type) to your widget tree. It simplifies the process of nesting multiple providers, avoiding deeply nested code.
```dart
MultiProvider(
  providers: [
    ChangeNotifierProvider(create: (context) => MyNotifier()),
    ChangeNotifierProvider(create: (context) => AnotherNotifier()),
  ],
  child: MyWidget(),
);
```
You can put this things inside the main screen of the app (such as HomeScreen), so the child widget can use `Consumer` or with `FutureBuilder` as per ref. [here](https://chatgpt.com/share/66e6d933-e75c-800c-a129-c1a44c588cdd)



