# 00. Introduction

## What is MangayomiKit?

`mangayomi-kit` is a lightweight, UI-agnostic **Kotlin/JVM library** (`com.github.verizonkert:mangayomi-kit`) that fetches, installs, and executes **Mangayomi-compatible extensions** in any JVM or Android application using an embedded **QuickJS** JavaScript engine (`io.github.dokar3:quickjs-kt`).

In Mangayomi's ecosystem, each extension is a self-contained script that scrapes or queries a website and returns standardized media metadata, chapters/episodes, and page/video/novel payloads. `mangayomi-kit` gives Kotlin and Android apps a clean, strongly typed `suspend` API (`MangayomiSource`) to run those extensions without bundling Flutter, `dart_eval`, or a headless WebView.

## Why Build & Use MangayomiKit?

1. **Decoupled from Flutter & UI:** Mangayomi itself is a Flutter application. Native Android (Jetpack Compose / Views) or JVM backend/CLI tools cannot easily embed a Flutter/Dart runtime just to run scrapers. `mangayomi-kit` brings the same extension format to pure Kotlin/JVM.
2. **Lightweight & Headless (QuickJS vs. WebView):** Running extensions in an Android `WebView` is heavy, tied to Android's UI thread/lifecycle, and unavailable on headless JVM servers. QuickJS is a tiny, fast C-based ES2020+ engine that runs identically on Android (via JNI) and desktop/server JVMs.
3. **Broad Ecosystem Compatibility:** Beyond native JavaScript extensions (`sourceCodeLanguage == 1`), `mangayomi-kit` includes `DartToJsConverter`—a best-effort transpiler that converts `dart_eval` extensions (`sourceCodeLanguage == 0`) into QuickJS-compatible JavaScript at runtime, unlocking repositories that distribute Dart-based sources.
4. **Batteries-Included Host Shims:** Extensions expect Mangayomi's global APIs (`MProvider`, `Client`, `Document`, `Element`, `SharedPreferences`, `CryptoJS`, `unpackJs`, and string helpers). `mangayomi-kit` implements these in Kotlin backed by battle-tested JVM libraries (`OkHttp`, `Jsoup`, `javax.crypto`).

## Purpose and Use Cases

- **Native Readers & Players:** Power Manga readers, Anime streaming apps, or Light Novel readers in Kotlin/Android using existing community repositories.
- **Aggregator / Multi-Source Apps:** Run Mangayomi sources alongside other extension kits (such as `aidoku-kit` or `seanime-kit`) behind a unified app domain model.
- **CLI Tools & Scrapers:** Build JVM command-line tools, catalog indexers, or automated metadata/health-check runners.
- **Extension Testing Harnesses:** Test and debug Mangayomi JS or Dart extensions locally with JUnit and standard stdout logging.

## Supported Platforms

| Platform | Requirements | Notes |
| :--- | :--- | :--- |
| **Android** | `minSdk` 24+, Java 17 bytecode | `quickjs-kt` bundles native `.so` libraries for `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`. |
| **JVM (Desktop / Server)** | JDK 17+ (`jvmToolchain(17)`) | Works on Windows, Linux, and macOS with no extra system dependencies. |

## Supported Media & Language Types

### Media Types (`MangayomiItemType`)

| Extension Type | `itemType` | Enum Value | Content Retrieval Method | Output |
| :--- | :--- | :--- | :--- | :--- |
| **Manga** | `0` | `MangayomiItemType.MANGA` | `getPageList(chapterUrl)` | `List<MangayomiPage>` (image URLs + headers) |
| **Anime** | `1` | `MangayomiItemType.ANIME` | `getVideoList(episodeUrl)` | `List<MangayomiVideo>` (streams, quality, subtitles, audio tracks) |
| **Novel** | `2` | `MangayomiItemType.NOVEL` | `getHtmlContent(chapterName, chapterUrl)` | `String` (chapter HTML body) |

### Extension Languages (`sourceCodeLanguage`)

| `sourceCodeLanguage` | Language | Support Status | How It Runs |
| :--- | :--- | :--- | :--- |
| `1` | **JavaScript** | **First-class** | Executed directly in QuickJS against `HOST_SHIM_JS`. |
| `0` | **Dart (`dart_eval`)** | **Best-effort** | Transpiled to JS by `DartToJsConverter` and executed with Dart compatibility shims (`includeDart = true` by default). |
