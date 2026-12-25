<img src=".github/banner.jpg" alt="NeruLibrary, a digital library app in Flutter, drawn as a library date slip" width="100%">

# NeruLibrary

A digital library for finding and reading free books, made to be easy on the eyes: you can read in light, dark, sepia, night or high contrast, and set the font the way you like it. On screen the app is called LiteraLib.

It is a work in progress. This is where each part stands:

| Part | State |
| --- | --- |
| Sign in and register by email, with Supabase | Works |
| Looking around as a guest | Works |
| Five reading themes and font settings | Works |
| Library, Discovery and Profile tabs | Open. The library is empty, and Discovery shows sample books |
| EPUB reader | Lists the chapters, with placeholder text |
| PDF reader | Page is built, no link to it yet |
| Project Gutenberg, Internet Archive and OpenLibrary | Code is written, not connected |
| SQLite database with full-text search | Code is written, not connected |
| Sync between devices, with conflict handling | Code is written, not connected |
| Bookmarks, highlights and a file manager | Code is written, not connected |

So you can sign in, change themes and try a demo of the reading tools today, but not read a book yet.

## Opening the library

Put `SUPABASE_URL` and `SUPABASE_ANON_KEY` in `.env`, then:

```bash
flutter pub get
flutter run
```

If the build complains about `assets/images/`, `assets/icons/` or `assets/json/`, create those folders or remove them from `pubspec.yaml`. `flutter test` runs the unit, widget and integration tests.

The code is split by feature in `lib/features` (authentication, library, discovery, reader), with config, network, database and sync in `lib/core`. State is handled with Riverpod.

This project is licensed under the MIT License.
