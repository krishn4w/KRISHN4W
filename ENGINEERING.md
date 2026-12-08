# Engineering portfolio

<img src="assets/editorial/engineering.svg" width="100%" alt="Documented technology and YURO native-preview code"/>

[Back to portfolio](README.md) · [Device gallery](GALLERY.md) · [Design showcase](SHOWCASE.md)

## Source composition

Audited the default branches of the six then-public app repositories on 7 December 2026. YRcine joined the public portfolio by 8 December 2026; its repository contains documentation, screenshots and an APK, not buildable source. Counted Git tree blob sizes for source extensions (.kt, .kts, .java, .cpp, .cc, .c, .h, .hpp, .py, .js, .mjs, .ts, .html, .css and .sh). Excluded Markdown, SVG design assets, images, binaries and XML configuration. The tree responses were not truncated.

| Published file | Bytes | Share |
| :--- | ---: | ---: |
| [MainActivity.kt](https://github.com/krishn4w/YURO-ANDROID/blob/main/native/app/src/main/java/com/yuro/nativeapp/MainActivity.kt) | 39,370 | 98.38% |
| [image.cpp](https://github.com/krishn4w/YURO-ANDROID/blob/main/native/app/src/main/cpp/image.cpp) | 648 | 1.62% |
| Total | 40,018 | 100% |

These are files from the separate YURO native preview. The repository's [native README](https://github.com/krishn4w/YURO-ANDROID/blob/main/native/README.md) distinguishes that preview from the Studio release. The other five app repositories in the 7 December audit contained documentation and artwork but no matching source files on the audited default branches. Therefore this measurement is not a whole-account language share, development-time metric, or a measurement of the released binaries. Private repositories are excluded.

## Documented technologies by project

| Product | Architecture / tools | Evidence |
| :--- | :--- | :--- |
| YURO OTAKU native preview | Kotlin Views, C++17/JNI, Media3, dedicated WebView, Gradle, SDK/NDK and CMake | [Native preview notes](https://github.com/krishn4w/YURO-ANDROID/blob/main/native/README.md) |
| YRcine | Native Android UI, WebView embeds, compatible DLNA casting, offline media | [Project documentation](https://github.com/krishn4w/YRcine) |
| Host-Yu | Android SDK 35, Python 3.11, Flask/WSGI, Gradle 8.9, JDK 17; local HTML/CSS/JS hosting | [Project documentation](https://github.com/krishn4w/Host-Yu) |
| Youplay | Ren’Py 8.6.2, Android runtime, native archive integration | [Build notes](https://github.com/krishn4w/Youplay/blob/main/docs/BUILDING.md) |
| YROP | Native Android, local-file editing and viewers, conventional image processing | [Feature guide](https://github.com/krishn4w/YROP/blob/main/docs/FEATURES.md) |
| Chess-Yu | Android WebView, JavaScript chess UI, chess.js, node-qrcode, Stockfish.js, Bluetooth bridge | [Engineering section](https://github.com/krishn4w/Chess-Yu#engineering) |
| MatH-Yu | Java, Android widgets and Canvas, Cartesian graphing and device sensors | [Project documentation](https://github.com/krishn4w/MatH-Yu-) |

The documented stack is not a claim that every dependency's source is publicly uploaded, and does not imply independently verified builds.

## Public release snapshot

| Product | Latest public APK tag | APK size (decimal MB) | Published (IST) |
| :--- | :--- | ---: | :--- |
| YURO OTAKU | [1.0.6](https://github.com/krishn4w/YURO-ANDROID/releases/tag/1.0.6) | 53.32 | 5 Dec 2026, 23:41 |
| Youplay | [1.0.0](https://github.com/krishn4w/Youplay/releases/tag/1.0.0) | 26.91 | 4 Dec 2026, 23:00 |
| Chess-Yu | [v1.0.0](https://github.com/krishn4w/Chess-Yu/releases/tag/v1.0.0) | 2.19 | 7 Dec 2026, 20:43 |
| MatH-Yu | [v1.0.1](https://github.com/krishn4w/MatH-Yu-/releases/tag/v1.0.1) | 0.12 | 7 Dec 2026, 20:43 |
| Host-Yu | [v1.0.0](https://github.com/krishn4w/Host-Yu/releases/tag/v1.0.0) | 13.15 | 7 Dec 2026, 20:46 |
| YRcine | [1.0.0 repository APK](https://github.com/krishn4w/YRcine/raw/main/downloads/YRcine-1.0.0-Caveat-release-signed.apk) | 1.56 | No tag; public availability verified 8 Dec 2026 |
| YROP | No published APK | — | — |

The earlier [YURO v1.0.4 release](https://github.com/krishn4w/YURO-ANDROID/releases/tag/v1.0.4) was published 4 Dec 2026, 00:48 IST (3 Dec 2026, 19:18 UTC). The timeline includes both YURO releases. All display times are converted from GitHub `published_at` timestamps to Indian Standard Time (UTC+05:30), shown to the minute. These are release publication times, not repository visibility-change dates.

Release information is from GitHub release and asset metadata on 7 December 2026. YRcine's repository-hosted installer was checked on 8 December. It is a snapshot, not live analytics or independent signature verification.

## Design principles

- Touch-first controls and restrained, readable interfaces.
- Local data and offline functionality where practical.
- Product-specific tools rather than identical feature sets.
- Release documentation, limitations and real screenshots separated from promotional illustrations.

[Back to portfolio](README.md)
