Flutter UI is consist of Tree of Widgets, that's why the paradigm of Declarative UI is fit in with Flutter and Compose. Let's recap one by one

## Routing
The routing within Flutter is simple, the route are defined within the `MaterialApp` or `CupertinoApp`, inside the `routes` properties.
You can use the `Navigator` class or create such a custom classes for navigation (later) for navigate within screen.
```dart
// main.dart
      initialRoute: '/',
      routes: {
        '/': (context) => const FirstScreen(),
        '/secondScreen': (context) => const SecondScreen(),
        '/secondScreenWithData': (context) => SecondScreenWithData(
            ModalRoute.of(context)?.settings.arguments as String),
        '/returnDataScreen': (context) => const ReturnDataScreen(),
        '/replacementScreen': (context) => const ReplacementScreen(),
        '/anotherScreen': (context) => const AnotherScreen(),
      },

// screen.dart (Button widget)
onPressed: () {
   Navigator.pushNamed(context, "/secondScreen");
}
```
Find out about `Navigation` and `Routing` [here](https://docs.flutter.dev/ui/navigation). You probably wondering what's the diff between `push` and `pushNamed`, here's the [answer](https://stackoverflow.com/questions/60463022/navigator-push-vs-navigator-pushnamed-when-passing-data-to-screen)

## Layout and Container
Basically a `Widget` will have it's constraint between the widget and the surrounding parents, this can be the `height` and `width` relative to its parent. One such example is that the usage of the `Column`, `Row` and `ContainerBox` as the parent / base for the widget below. Normally, you would put a `Container` inside some `Expandable` or `Flexible` widget so there's no overflow of the widget.
```dart
Row (
children: [
    Expanded(
      child: Container(
        color: Colors.red,
        child: Text('Hello! This is a very long Text!'),
      ),
    ),
  ]
);
```

## Themes and Typography
Material Design, one of the Google guidelines for design and develop with the Material Component (this module are using the Material-2 for guidelines), you can look up the Material Studies based on the Material-2 page [here](https://m2.material.io/design/material-theming/overview.html). But nonetheless, the flutter dev told you to Migrate to Material-3

For the typography itself, you can use the [google_fonts](https://pub.dev/packages/google_fonts) package as it follows the Material-3 guidelines, One example is like this (btw you'll get a error message since the token in Material-2 and Material-3 are different).
```dart
// text_themes.dart
final myTextTheme = TextTheme(
  headline1: GoogleFonts.lemonada(
      fontSize: 82, fontWeight: FontWeight.w300, letterSpacing: -1.5),
  headline2: GoogleFonts.lemonada(
      fontSize: 51, fontWeight: FontWeight.w300, letterSpacing: -0.5),
  headline3: GoogleFonts.lemonada(fontSize: 41, fontWeight: FontWeight.w400),
  headline4: GoogleFonts.lemonada(
      fontSize: 29, fontWeight: FontWeight.w400, letterSpacing: 0.25),
  headline5: GoogleFonts.lemonada(fontSize: 20, fontWeight: FontWeight.w400),
  headline6: GoogleFonts.lemonada(
      fontSize: 17, fontWeight: FontWeight.w500, letterSpacing: 0.15),
  subtitle1: GoogleFonts.lemonada(
      fontSize: 14, fontWeight: FontWeight.w400, letterSpacing: 0.15),
  subtitle2: GoogleFonts.lemonada(
      fontSize: 12, fontWeight: FontWeight.w500, letterSpacing: 0.1),
  bodyText1: GoogleFonts.sourceSerifPro(
      fontSize: 18, fontWeight: FontWeight.w400, letterSpacing: 0.5),
  bodyText2: GoogleFonts.sourceSerifPro(
      fontSize: 16, fontWeight: FontWeight.w400, letterSpacing: 0.25),
  button: GoogleFonts.sourceSerifPro(
      fontSize: 16, fontWeight: FontWeight.w500, letterSpacing: 1.25),
  caption: GoogleFonts.sourceSerifPro(
      fontSize: 14, fontWeight: FontWeight.w400, letterSpacing: 0.4),
  overline: GoogleFonts.sourceSerifPro(
      fontSize: 11, fontWeight: FontWeight.w400, letterSpacing: 1.5),
);
```
You can look at the Material-3 token [here](https://m3.material.io/styles/typography/type-scale-tokens)

## Cupertino and Material
Lastly in this topic, we're using the `Material` as the base of our app, but Material are the guidelines for Android, and yet for the Apple ecosystem, it have it's own guidelines, such as `Cupertino`. This mean that you can create such as Widget to distinguish between the platforms, of either Android or Ios before building it.
```dart
// PlatformWidget.dart
class PlatformWidget extends StatelessWidget {
  final WidgetBuilder androidBuilder;
  final WidgetBuilder iosBuilder;
 
  const PlatformWidget({Key? key, required this.androidBuilder, required this.iosBuilder}) : super(key: key);
 
  @override
  Widget build(BuildContext context) {
    switch (defaultTargetPlatform) {
      case TargetPlatform.android:
        return androidBuilder(context);
      case TargetPlatform.iOS:
        return iosBuilder(context);
      default:
        return androidBuilder(context);
    }
  }
}
```
with this way, we can put the PlatformWidget on the `Widget build()` on the home screen to determine to load the UI based on which platform, normally the ui would look differ in the implementation of the `Scaffold` / `Appbar`. but the possibility is limitless
```dart
// Screen.dart
@override
Widget build(BuildContext context) {
  return PlatformWidget(
    androidBuilder: _buildAndroid,
    iosBuilder: _buildIos,
  );
}

// Android Specifid AppBar
Widget _buildAndroid(BuildContext context) {
  return Scaffold(
    appBar: AppBar(
      title: const Text('News App'),
    ),
    body: _buildList(context),
  );
}

// IOS Specific Appbar 
Widget _buildIos(BuildContext context) {
  return CupertinoPageScaffold(
    navigationBar: CupertinoNavigationBar(
      middle: const Text('News App'),
    ),
    child: _buildList(context),
  );
}

// Widget for loading the content
Widget _buildList(BuildContext context) {
  return FutureBuilder<String>(
    future: DefaultAssetBundle.of(context).loadString('assets/articles.json'),
    builder: (context, snapshot) {
      final List<Article> articles = parseArticles(snapshot.data);
      return ListView.builder(
        itemCount: articles.length,
        itemBuilder: (context, index) {
          return _buildArticleItem(context, articles[index]);
        },
      );
    },
  );
}
```
