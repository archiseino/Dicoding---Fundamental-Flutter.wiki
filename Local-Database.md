There are several ways to save your data locally, here's some of them

## SharedPreferences
You can use the [shared pref](https://pub.dev/packages/shared_preferences) package to store key-value objects within your memory, here's some simple implementation:
```dart
// Set your pref
final SharedPreferences prefs = await SharedPreferences.getInstance();
prefs.setString('yourKey', 'yourValue');

// Get your pref
final SharedPreferences prefs = await _prefs;
final String preferenceValue = prefs.getString('yourKey') ?? 'defaultValue';

// Remove your pref
final prefs = await SharedPreferences.getInstance();
prefs.remove('isFirstLaunch');
```

## SQLite
SQLite, an light database instance to store your data inside the App, you can use this with the [sqflite](https://pub.dev/packages/sqflite) package. Best practice of this is to have your `DatabaseHelper` classes contains the initialization and mechanism to CRUD the data + Providers to relay that data to the screen. Here's simple notes example with `sqflite`
```dart
// DatabaseHelper
class DatabaseHelper {
  static DatabaseHelper? _databaseHelper;
  static late Database _database;
  static const String _tableName = 'notes';

  DatabaseHelper._internal() {
    _databaseHelper = this;
  }

  factory DatabaseHelper() => _databaseHelper ?? DatabaseHelper._internal();

  Future<Database> get database async {
    _database = await _initializeDatabase();
    return _database;
  }

  Future<Database> _initializeDatabase() async {
    var path = await getDatabasesPath();
    var db = openDatabase(
      join(path, "notes_db.db"),
      onCreate: (db, version) async {
        await db.execute(
            '''CREATE TABLE $_tableName (
               id INTEGER PRIMARY KEY,
               title TEXT, description TEXT
             )''',
          );
      },
      version: 1,
    );
    return db;
  }

  Future<void> insertNote(Note note) async {
    final Database db = await database;
    await db.insert(_tableName, note.toMap());
    print("Data saved");
  }

  Future<List<Note>> getNotes() async {
    final Database db = await database;
    List<Map<String, dynamic>> results = await db.query(_tableName);

    return results.map((res) => Note.fromMap(res)).toList();
  }

  Future<Note> getNoteById(int id) async {
    final Database db = await database;
    List<Map<String, dynamic>> results = await db.query(
      _tableName,
      where: 'id = ?',
      whereArgs: [id],
    );

    return results.map((res) => Note.fromMap(res)).first;
  }

  Future<void> updateNote(Note note) async {
    final Database db = await database;

    await db.update(_tableName, note.toMap(), where: "id: ?", whereArgs: [note.id]);
  }

  Future<void> deleteNote(int id) async {
    final db = await database;

    await db.delete(
      _tableName,
      where: 'id = ?',
      whereArgs: [id],
    );
  }

}
```
Look that we're using the `Singleton` pattern to make sure only one instance of `Databsase` is created, now we can create some Provider to relay this data to the screen
```dart
// DatabaseProvider
class DbProvider extends ChangeNotifier {
  List<Note> _notes = [];
  late DatabaseHelper _dbHelper;

  List<Note> get notes => _notes;

  DbProvider() {
    _dbHelper = DatabaseHelper();
    _getAllNotes();
  }

  void _getAllNotes() async {
    _notes = await _dbHelper.getNotes();
    notifyListeners();
  }

  Future<void> addNote(Note note) async {
    await _dbHelper.insertNote(note);
    _getAllNotes();
  }

  Future<Note> getNoteById(int id) async {
    return await _dbHelper.getNoteById(id);
  }

  void updateNote(Note note) async {
    await _dbHelper.updateNote(note);
    _getAllNotes();
  }

  void deleteNote(int id) async {
    await _dbHelper.deleteNote(id);
    _getAllNotes();
  }

}
```