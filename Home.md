# MangayomiKit Wiki

**Technical Documentation & Developer Reference** for `mangayomi-kit` (`com.github.verizonkert:mangayomi-kit:0.1.0`).

`mangayomi-kit` is a standalone, UI-agnostic **Kotlin/JVM & Android** library for discovering, installing, and executing **Mangayomi-compatible extensions** inside a sandboxed **QuickJS** runtime (`quickjs-kt`). It supports **Manga**, **Anime**, and **Light Novel** extensions—both native JavaScript (`sourceCodeLanguage == 1`) and best-effort transpiled Dart (`sourceCodeLanguage == 0`) extensions.

> **Why `mangayomi-kit` exists:** Mangayomi's extension ecosystem is large and actively maintained, but running those extensions in a native Android or JVM app normally requires embedding Flutter and `dart_eval` or building a custom WebView bridge. `mangayomi-kit` solves this by providing a lightweight, headless Kotlin/QuickJS engine with full host shims (`Client`, `Document`, `SharedPreferences`, `CryptoJS`, and Mangayomi data classes) behind a clean `suspend` Kotlin API.

## Documentation Index

| Section | What You'll Learn |
| :--- | :--- |
| [00. Introduction](00-Introduction) | What `mangayomi-kit` is, why it was built, use cases, supported platforms, and media/language types |
| [01. Architecture](01-Architecture) | System layers, project layout, per-call QuickJS lifecycle, Kotlin–JS bridge, and design rationale |
| [02. Installation & Setup](02-Installation-and-Setup) | Requirements, Gradle/Maven setup, Android vs. JVM considerations, and a complete first example |
| [03. JavaScript Runtime](03-JavaScript-Runtime) | How `MangayomiJsRuntime` works, why per-call isolation is used, error enrichment, and Dart transpilation |
| [04. Host API Bindings](04-Host-API-Bindings) | Detailed reference for `MProvider`, `Client`, `Document`/`Element`, `SharedPreferences`, `CryptoJS`, and Dart shims |
| [05. Extension System](05-Extension-System) | `DefaultExtension` contract, `MangayomiManifest`, Manga/Anime/Novel flows, and Dart-to-JS conversion |
| [06. Repository System](06-Repository-System) | How repo indexes work, `MangayomiRepoParser`, filtering rules, and common repository pitfalls |
| [07. Extension Management](07-Extension-Management) | `MangayomiKitManager` disk layout, caching, preference storage, updates, and uninstallation |
| [08. Source API](08-Source-API) | Typed Kotlin `MangayomiSource` methods, models, status mapping, and filter/preference JSON |
| [09. Development](09-Development) | Building from source, debugging JS logs, adding new host bindings, testing, and publishing |
| [10. Integration & Research](10-Integration-and-Research) | Host app integration, domain mapping, Cloudflare/`CookieJar` handling, security, performance, and license |

## Additional References
- [[Repo JSON Examples|Repo-JSON-Examples]] — Annotated JSON examples for `index.json`, `anime_index.json`, and `novel_index.json`
- [[Repos & Supported Apps|Ecosystem-and-Repos]] — Community extension repositories, upstream forks, and compatible apps
