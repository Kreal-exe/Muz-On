<p align="center">
  <img src="docs/logo.png" width="112" alt="Muz On logo">
</p>

<h1 align="center">Muz On</h1>

<p align="center">
  <b>A full music player for Android that brings your Apple Music library with it.</b><br>
  Your own files, your Mac's playlists in the same order, smart playlists that keep following their rules,<br>
  hearts that go back to Music on the Mac, all in a bold, fast interface made for foldables too.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-11%2B-3DDC84?logo=android&logoColor=white" alt="Android 11+">
  <img src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin, Jetpack Compose">
  <img src="https://img.shields.io/badge/Media3-ExoPlayer-FF6F00" alt="Media3 ExoPlayer">
  <img src="https://img.shields.io/badge/Apple%20Music-iTunes%20library-FA243C?logo=applemusic&logoColor=white" alt="Apple Music and iTunes library">
  <img src="https://img.shields.io/badge/120%20Hz-ready-E8542E" alt="120 Hz">
  <img src="https://img.shields.io/badge/languages-14-22D3EE" alt="14 languages">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-34D399" alt="MIT"></a>
</p>

<p align="center">
  <img src="docs/demo.webp" width="760" alt="The outer screen and the inner screen of a foldable side by side, in step: the player opens and folds back, then the tabs: songs, artists, albums, playlists, and home again">
</p>
<p align="center"><sub>Phone screen and inner screen of a foldable</sub></p>

## About

Muz On plays the music files on your phone. It is a complete player on its own: library, queue, lyrics, playlists, a notification with controls, and settings for how all of it behaves.

It also does something no other Android player does. It reads the library of **Music on the Mac (formerly iTunes)**, the `Library.musicdb` file itself, so the phone shows the library you already curated:

- every playlist, with the same tracks in the same order;
- smart playlists that keep following the rules you set on the Mac;
- the same artists, albums and favourites.

Hearts and playlist changes made on the phone go back to Music on the Mac, or to iTunes on Windows: new playlists, songs added, removed or moved, names, deletions. The iTunes library of an older computer can be rebuilt from the same data.

No account, no cloud, no ads, no analytics.

## Highlights

**Your Apple Music library, exactly.** All playlists match the Mac track for track. An MP3 entry plays its FLAC copy when that is the file on the phone.

**Smart playlists that stay smart.** The rules of each smart playlist are evaluated on the phone: favourite, artist, album, genre, year, play count, name and nested groups. Heart a song, and a playlist such as "Favourite Juice WRLD" updates at once, by the Mac's own rules.

**A player like a card.** The cover is in front, with the sung line of the lyrics on it. The queue sits on a card below, numbered both ways from the current track, and scrolling stops at the current track. One swipe folds the player into the mini player, and its buttons fly to their places there.

<table align="center">
  <tr>
    <td align="center"><img src="docs/demo-morph.webp" width="270" alt="One swipe up opens the player from the mini player, one swipe down folds it back, on the phone screen"></td>
    <td align="center"><img src="docs/demo-morph-fold.webp" width="430" alt="The same on the inner screen, with the two-column player and the sung line lit"></td>
  </tr>
</table>

**Lyrics that keep up.** Timed lyrics come from the files or from a `.lrc` file beside them. The sung line stays in view, is lit a moment early, and comes straight back after a seek. Bluetooth delay is taken into account.

**Made for foldables.** On the inner screen the player has two columns: artwork, controls and half a screen of lyrics on the left, the queue on the right. Tabs stay at the bottom, as on a tablet.

**Smooth at your screen's top rate.** Animations run at 120 Hz or more. Tabs swipe sideways, a second tap on a tab glides its list to the top, and back always returns to where you came from.

## Screens

| Phone: home | Phone: songs | Phone: player | Phone: settings |
|:--:|:--:|:--:|:--:|
| <img src="docs/screens/phone-home.png" width="190" alt="Home with tiles and playlists"> | <img src="docs/screens/phone-songs.png" width="190" alt="Songs sorted by title, with the alphabet"> | <img src="docs/screens/phone-player.png" width="190" alt="Player with the lyrics on the cover and the queue card"> | <img src="docs/screens/phone-settings.png" width="190" alt="Settings: themes, colours, app icons"> |

| Inner screen: home | Inner screen: player with lyrics | Inner screen: albums |
|:--:|:--:|:--:|
| <img src="docs/screens/fold-home.png" width="260" alt="Home on the inner screen of a foldable"> | <img src="docs/screens/fold-player.png" width="260" alt="Two-column player with lyrics and the queue"> | <img src="docs/screens/fold-albums.png" width="260" alt="Albums on the inner screen"> |

## Features

### Library

- Reads Music's `Library.musicdb`, the encrypted, compressed database Music writes on the Mac.
- Playlists in their exact order, from the order file Music shows.
- Smart playlists evaluated on the phone, so changes made on the phone follow the rules.
- Artists and albums grouped as Music groups them, album artist first.
- Covers from each track's own tags; an online lookup only for tracks that have none.
- The library folder is `Music/Music Library.musiclibrary` by default; any other folder can be chosen in Settings.
- Songs whose file is not on the phone are hidden and not counted; a setting shows them.
- Files added or deleted on the phone show up by themselves.
- Without a Mac library, Muz On plays the files on the phone and keeps Favourites and your playlists as M3U8 files in `Music/Playlists`.

### Playback

- Media3 ExoPlayer: gapless playback, speed, skip silence, sleep timer.
- Play next and add to queue, kept right under shuffle; shuffle starts with the track you chose.
- Remove from the queue, or clear it.
- Shuffle, repeat and the whole queue come back after a restart.
- Hold previous or next to seek by a step you choose; swipe the cover to change track.
- A heart in the notification and on the lock screen.
- Pause or lower the volume for short sounds such as messages and navigation.
- Resume when headphones connect; keep playing when the app is swiped away.
- Files that cannot play are skipped.

### Lyrics

- Timed (LRC) and plain lyrics from the tags, or from a `.lrc` file next to the song.
- The sung line on the cover, in a bubble above the mini player, in the two-column player and in a lyrics window.
- Tap a line to jump to it; select and copy the text.
- No lyrics, no lyrics button.

### Browsing

- Home with search on top and tiles with covers: Playlists, Artists, Albums, Songs, Recent, Genres, History, Most played, Folders.
- Sort any list by title, artist, album, year, date added, duration or genre, either way round.
- An alphabet along lists sorted by name: touch a letter or slide along it.
- Search that forgives: words in any order, no matter the case, accents, ё/е, brackets or the keyboard layout ("time session" finds "Time (Session Edit)"). A search field on every list.
- Pick many songs with a long press: play, play next, queue, add to a playlist, heart them; in a playlist also remove, move to another playlist, to the top or the bottom.
- Playlists you can change: make one and fill it with the + button, drag songs into order, rename and delete. Regular playlists of Music and iTunes can be changed too; smart ones follow their rules.
- Long press or ⋮ on everything: play, play next, add to queue, add to playlist, go to album or artist, share the file, track details.

### Make it yours

- Home: add, hide, drag and resize tiles.
- Tabs: reorder or hide them; open on Home or on the last tab.
- Three themes: Poster (flat and bold), Detailed (colourful drawn icons) and Aero (glossy).
- Light, dark or black; 14 accent colours; a player tinted with each cover's colour.
- Ten launcher icons.
- 14 languages: English, Russian, Ukrainian, German, French, Spanish, Portuguese (Brazil), Italian, Polish, Turkish, Dutch, Japanese, Korean, Chinese.

## Your Mac library on the phone

Music keeps its library in `~/Music/Music/Music Library.musiclibrary` on the Mac. With the phone connected over USB or Wi-Fi (adb), run:

```bash
tools/sync-library.sh
```

The script works both ways:

1. applies in Music what was changed on the phone (`library-changes.json`, by `tools/apply-changes.js`): hearts, which Music then follows in its smart playlists; playlists made on the phone; songs added, removed or moved, names changed and playlists deleted in regular playlists. Smart playlists are left to their rules. Running it twice never makes a playlist twice;
   A heart set on a song the phone knew only as a file (copied there before Music had it) is found in Music by its path, and once the Mac library has the song the heart stays on it;
2. copies to the phone the songs of the Mac library whose files it does not have yet, into the same folders (`~/Music/<path>` → `Music/<path>`), and hands them to the phone's media library. Nothing on the phone is deleted or overwritten; `MUZON_NO_FILES=1 tools/sync-library.sh` skips this step. Folders listed in `~/Library/Application Support/Muz On/sync-exceptions.txt`, one per line under `Music/` (`#` for notes), are never copied — an album the phone keeps in another format, for example;
3. writes `playlist-order.txt`, the order each playlist shows in Music (Music keeps that sort in macOS settings, not in the library);
4. copies `Library.musicdb`, the order file and the list of applied changes to `Music/Music/Music Library.musiclibrary` on the phone, which then shows Music's playlists as they now are.

Until a sync, changed playlists show "Waiting for sync with the computer", and Settings counts what is waiting.

In Muz On, choose the `Music` folder once; Settings → Music library points it at another folder.

A track is matched to its file on the phone by path, by name, or by its MP3/FLAC twin. The database format is undocumented and may change with an update of Music; if it cannot be read, Muz On falls back to the files on the phone.

## iTunes on Windows

Muz On also reads the XML library iTunes writes (`iTunes Music Library.xml`; turn on Edit → Preferences → Advanced → "Share iTunes Library XML with other applications"). With adb on the PATH and the phone connected, double-click `tools\windows\sync-library.cmd`, or run:

```powershell
powershell -ExecutionPolicy Bypass -File tools\windows\sync-library.ps1
```

It applies the phone's playlist changes through the iTunes COM interface and copies the XML library to `Music/iTunes` on the phone. Hearts cannot go to iTunes on Windows: its COM interface has no "loved" property, so they stay on the phone until a Mac sync or until set by hand. A library exported from Music on the Mac (File → Library → Export Library) is read the same way.

## An old iTunes library

`tools/itunes/itl.py` rebuilds an `iTunes Library.itl` (iTunes 12 on Windows) from the Music library: every song, every playlist in the same order, hearts and play counts, with paths mapped to the Windows drive. It can also start from the phone's copy of the library, hearts set on the phone included. See [tools/itunes/README.md](tools/itunes/README.md). Keep a copy of the old file.

## Permissions

| Permission | What it is for |
|:--|:--|
| `READ_MEDIA_AUDIO` (`READ_EXTERNAL_STORAGE` before Android 13) | find and play your music files |
| Folder access (Storage Access Framework) | read the library copy and keep playlist files in the folder you choose |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `WAKE_LOCK` | keep the music playing with the screen off |
| `POST_NOTIFICATIONS` | the playback notification |
| `INTERNET` | only to find a missing cover by artist and title (Deezer, iTunes Search); it can be switched off |

## Building

JDK 25 runs Gradle; `compileSdk` is 37, `targetSdk` 36, `minSdk` 30 (Android 11).

```bash
./gradlew :app:assembleRelease
```

Releases build themselves: pushing a tag `v*` makes GitHub Actions (`.github/workflows/release.yml`) build the APK, sign it with the Muz On key kept in the repository's secrets, and put it on that tag's release. "Run workflow" builds any tag again.

Release signing reads `release.keystoreFile`, `release.keystorePassword`, `release.keyAlias` and `release.keyPassword` from `~/.gradle/gradle.properties`.

A check against a real library runs as a unit test. Point `MUZON_CHECK` at a folder with a copy of `Library.musicdb`, the `music-order.txt` written by `tools/playlist-order.applescript`, and a `phone-files.txt` list of the phone's music files:

```bash
MUZON_CHECK=/path/to/check ./gradlew :app:testDebugUnitTest
```

A project inside a folder iCloud syncs (such as `~/Documents`) should build elsewhere: iCloud copies files it sees changing and the build then finds every class twice. Set `muzon.buildDir=/some/folder` in `~/.gradle/gradle.properties`.

`./gradlew :app:assembleDebug` and `:app:assemblePreview` (the optimized build, signed with the debug key) install as `dev.kreal.muzon.debug`, beside the release app, with their own playlist folder.

Launcher icons are drawn on a Mac by `tools/icon/make_icons.m`; translations live in `tools/gen_strings.py`; the demo animations are screen recordings laid into a phone by `tools/demo/make.sh`.

## Project layout

| Path | What is there |
|:--|:--|
| `data/MusicDb.kt` | reads `Library.musicdb`: decryption, sections, tracks, playlists |
| `data/ItunesXml.kt` | reads the XML library of iTunes on Windows or one exported from Music |
| `data/Search.kt` | search by words in any order, ignoring case, accents and layout |
| `data/SmartRules.kt` | evaluates smart playlist rules |
| `data/PathResolver.kt` | matches library entries to files on the phone |
| `data/LibraryRepository.kt` | builds the library: hearts, own playlists, changes waiting for the computer, filters |
| `playback/` | the Media3 service, queue and notification |
| `ui/` | Compose screens, the player, themes |
| `tools/` | library sync for the Mac (`sync-library.sh`, `apply-changes.js`) and Windows (`windows/`), playlist order, iTunes library, icons, translations |

## Licence

MIT, see [LICENSE](LICENSE). Built with [Media3](https://developer.android.com/media/media3), [Jetpack Compose](https://developer.android.com/compose), [Coil](https://coil-kt.github.io/coil/) and [jaudiotagger](https://github.com/chr56/jaudiotagger). Fonts: Unbounded and Golos Text under the SIL Open Font License, see `docs/licenses`.

Muz On is not affiliated with Apple. Music and iTunes are trademarks of Apple Inc.
