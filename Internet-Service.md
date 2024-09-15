Let's dive in into Api Services with Flutter

## JSON Parsing
The way in dart to get an API in JSON response, is to map the JSON format into respective of its data classes, here's the description of some data classes.
```dart
class User {
  final String id;
  final String name;
  final String address;
  List<String> hobbies;

 
  User({required this.id, required this.name, required this.address, required this.hobbies});

    // Mapping factory rom JSON into the data classses with Named Constructor
    factory User.fromJson(Map<String, dynamic> json) {
    return User(
      id: json['id'] as String,
      name: json['name'] as String,
      address: json['address'] as String,
      hobbies: List<String>.from(json["hobbies"].map((x) => x)),
    );
    }
}
```
For another object (nesting objects) inside the JSON response, you can create another class for that, with this example
```dart
class User {
  String id;
  String name;
  String address;
  SocialMedia socialMedia;
 
  User({
    required this.id,
    required this.name,
    required this.address,
    required this.socialMedia,
  });
 
  factory User.fromJson(Map<String, dynamic> json) => User(
        id: json["id"],
        name: json["name"],
        address: json["address"],
        socialMedia: SocialMedia.fromJson(json["social_media"]),
      );
}
 
class SocialMedia {
  String instagram;
  String twitter;
 
  SocialMedia({
    required this.instagram,
    required this.twitter,
  });
 
  factory SocialMedia.fromJson(Map<String, dynamic> json) => SocialMedia(
        instagram: json["instagram"],
        twitter: json["twitter"],
      );
}
```

at the end you can use this data classes generator [Quicktype](https://app.quicktype.io/) for make a data classes.

## HTTP Package
One way to make an API calls inside the Flutter is to use the [HTTP](https://pub.dev/packages/http) package. The implementation is quite simple, and it works best asynchronously with `Future` and `FutureBuilder`
```dart
Future<Album> fetchAlbum() async {
  final response = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/albums/1'));
 
  if (response.statusCode == 200) {
    return Album.fromJson(json.decode(response.body));
  } else {
    throw Exception('Failed to load album');
  }
}
```
As for `note`, you shouldn't call this method inside the `Widget build()` since the build will be called whenever there's some changes in UI /state, You can use the `initState()` for one time call or `FutureBuilder` to invoke API call.
```dart
class _AlbumPageState extends State<AlbumPage> {
 
 late Future<Album> _futureAlbum;
 
 @override
 void initState() {
   super.initState();
   _futureAlbum = fetchAlbum();
 }

}
```
Here's the usage of FutureBuilder as the Widget to display the data, it rebuilds after API call is complete.
```dart
FutureBuilder<Album>(
 future: _futureAlbum,
 builder: (context, snapshot) {
   var state = snapshot.connectionState;
   if (state != ConnectionState.done) {
     return Center(child: CircularProgressIndicator());
   } else {
     if (snapshot.hasData) {
       return Text(snapshot.data!.title);
     } else if (snapshot.hasError) {
       return Center(child: Text("${snapshot.error}"));
     } else {
       return Text('');
     }
   }
 },
),
```

## Calling Api Services with Provider
This method of works is look alike with the MVVM architecture in Android, where the Provider handle the logic data, given the ApiService class 
```dart
// ApiService

import 'package:http/http.dart' as http;

class ApiService {
  static const String _baseUrl = 'https://newsapi.org/v2/';
  static const String _apiKey = 'YOUR_API_KEY';
  static const String _category = 'business';
  static const String _country = 'us';
 
  Future<ArticlesResult> topHeadlines() async {
    final response = await http.get(Uri.parse("${_baseUrl}top-headlines?country=$_country&category=$_category&apiKey=$_apiKey"));
    if (response.statusCode == 200) {
      return ArticlesResult.fromJson(json.decode(response.body));
    } else {
      throw Exception('Failed to load top headlines');
    }
  }
}
```
You can create the provider that call this API and store it result and the state of the connection inside the provider before using Consumer to built the widget.
```dart
enum ResultState { loading, noData, hasData, error }
 
class NewsProvider extends ChangeNotifier {
  final ApiService apiService;
 
  NewsProvider({required this.apiService}) {
    _fetchAllArticle();
  }
 
  late ArticlesResult _articlesResult;
  late ResultState _state;
  String _message = '';
 
  String get message => _message;
 
  ArticlesResult get result => _articlesResult;
 
  ResultState get state => _state;
 
  Future<dynamic> _fetchAllArticle() async {
    try {
      _state = ResultState.loading;
      notifyListeners();
      final article = await apiService.topHeadlines();
      if (article.articles.isEmpty) {
        _state = ResultState.noData;
        notifyListeners();
        return _message = 'Empty Data';
      } else {
        _state = ResultState.hasData;
        notifyListeners();
        return _articlesResult = article;
      }
    } catch (e) {
      _state = ResultState.error;
      notifyListeners();
      return _message = 'Error --> $e';
    }
  }
}
```
And lastly you can observe the result and the state with the Consumer, it look different with `FutureBuilder`, but in principal, it shared the same principle to check whether the connection is successfully done or not.
```dart
  Widget _buildList() {
    return Consumer<NewsProvider>(
      builder: (context, state, _) {
        if (state.state == ResultState.loading) {
          return const Center(child: CircularProgressIndicator());
        } else if (state.state == ResultState.hasData) {
          return ListView.builder(
            shrinkWrap: true,
            itemCount: state.result.articles.length,
            itemBuilder: (context, index) {
              var article = state.result.articles[index];
              return CardArticle(article: article);
            },
          );
        } else if (state.state == ResultState.noData) {
          return Center(
            child: Material(
              child: Text(state.message),
            ),
          );
        } else if (state.state == ResultState.error) {
          return Center(
            child: Material(
              child: Text(state.message),
            ),
          );
        } else {
          return const Center(
            child: Material(
              child: Text(''),
            ),
          );
        }
      },
    );
  }
```

