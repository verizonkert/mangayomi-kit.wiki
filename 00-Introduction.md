# 00. Introduction

## What is MangayomiKit?

`mangayomi-kit` is a lightweight, UI-agnostic **Kotlin/JVM library** that executes **Mangayomi-compatible JavaScript extensions** (`class DefaultExtension extends MProvider`) in any JVM or Android application using **QuickJS** (`io.github.dokar3:quickjs-kt`).

## Purpose and Use Cases

- Embed Mangayomi's JavaScript extension ecosystem into native **Android** apps (Jetpack Compose or Views) or **JVM** tools/backends without bundling Flutter or the full Mangayomi app.
- Build custom readers, anime players, novel readers, metadata scrapers, or automated extension test harnesses.

## Key Features

- **Full Media Support:** Runs **Manga** (`itemType = 0`), **Anime** (`itemType = 1`), and **Light Novel** (`itemType = 2`) JS extensions.
- **Sandboxed QuickJS Runtime (`MangayomiJsRuntime`):** Evaluates extension scripts in isolated QuickJS instances with host bindings.
- **Complete Host Shims:** Provides `MProvider`, `Client` (OkHttp), `Document` & `Element` (Jsoup CSS + XPath), `SharedPreferences` (with `getSourcePreferences()` defaults), `CryptoJS`, `atob`/`btoa`, `unpackJs`, and `String.prototype` helpers.
- **Repository Parser (`MangayomiRepoParser`):** Parses `index.json`, `anime_index.json`, and `novel_index.json`, filtering to JS extensions (`sourceCodeLanguage == 1`).
- **Disk Extension Manager (`MangayomiKitManager`):** Handles downloading, installing, listing, caching, preferences, and uninstalling extensions.

## Supported Platforms

- **Android** (`minSdk` 24+, Kotlin/JVM 17 bytecode)
- **JVM** (Java 17+, Windows / Linux / macOS)

## Supported Extension Types

| Extension Type | `itemType` | `MangayomiItemType` | Content Method |
| :--- | :--- | :--- | :--- |
| **Manga** | `0` | `MANGA` | `getPageList(chapterUrl)` |
| **Anime** | `1` | `ANIME` | `getVideoList(episodeUrl)` |
| **Novel** | `2` | `NOVEL` | `getHtmlContent(chapterName, chapterUrl)` |

> **Note:** Only JavaScript extensions (`sourceCodeLanguage == 1`) are supported. Dart extensions (`sourceCodeLanguage == 0`) are automatically skipped.
