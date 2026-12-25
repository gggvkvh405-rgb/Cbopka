# ByAzen

![ByAzen black-and-white icon](app/src/main/res/drawable/icon.png)

ByAzen is an Android music player with a black-and-white rebrand. It includes the Mochy music-playback, library, lyrics, import, and module features, with a new ByAzen launcher identity.

> **Attribution and license:** ByAzen is a modified fork of [Mochy Music](https://github.com/realidkroo/Mochy-Music) by **realidkroo** and its contributors. The original project is licensed under **GPL-3.0**. The original `LICENSE`, copyright notices, and third-party notices are retained. See [`NOTICE`](NOTICE) for the fork attribution.

## Features

- Local and online music playback
- Library, playlists, lyrics, and offline downloads
- Audio effects and equalizer tools
- Android Auto, widgets, and TV support
- Multiple build flavors and module integrations

## Build an APK

Requirements: a JDK supported by the project's Android Gradle Plugin, Android SDK 37, and NDK 27.0.12077973.

```bash
./gradlew :app:assembleUniversalFossDebug
```

The debug APK is written under `app/build/outputs/apk/`. For a release build, use `./gradlew :app:assembleUniversalFossRelease` and configure release signing in `local.properties` or the environment.

## Compatibility

The application ID, database filename, module-pack extension, and upstream service endpoints intentionally remain unchanged. This keeps existing installations, saved libraries, and module packs compatible with this rebrand.

## Original credits

ByAzen retains the credits and notices of the projects it builds on, including Mochy Music, [Vivi-music](https://github.com/vivizzz007/vivi-music), [Metrolist](https://github.com/MetrolistGroup/Metrolist), [Monochrome](https://github.com/monochrome-music/monochrome), and the other projects listed in the original project documentation and [`app/src/main/assets/licenses/third_party_notices.txt`](app/src/main/assets/licenses/third_party_notices.txt).

The upstream project and its release history remain available at [github.com/realidkroo/Mochy-Music](https://github.com/realidkroo/Mochy-Music).
