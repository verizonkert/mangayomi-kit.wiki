# MangayomiKit Wiki

Complete developer documentation for **MangayomiKit** (`com.github.verizonkert:mangayomi-kit`) — a standalone, UI-agnostic **Kotlin/JVM & Android** library for discovering, installing, and executing **Mangayomi-compatible extensions** inside a sandboxed **QuickJS** runtime (`quickjs-kt`).

> **Why `mangayomi-kit` exists:** Mangayomi's extension ecosystem is large and actively maintained, but running those extensions in a native Android or JVM app normally requires embedding Flutter and `dart_eval` or building a custom WebView bridge. `mangayomi-kit` provides a lightweight, headless Kotlin/QuickJS engine with full host shims (`Client`, `Document`, `SharedPreferences`, `CryptoJS`, and Dart-to-JS conversion) behind a clean `suspend` Kotlin API.

---

## Key Features

- **All 3 Media Types:** Manga (`itemType == 0`), Anime (`itemType == 1`), and Light Novel (`itemType == 2`).
- **Dual Extension Language Support:** Native **JavaScript** (`sourceCodeLanguage == 1`) + best-effort **Dart (`dart_eval`)** (`sourceCodeLanguage == 0`) via `DartToJsConverter`.
- **Sandboxed Per-Call QuickJS Execution:** Fresh QuickJS instance per call — zero cross-extension state leaks.
- **Full Host Shims:** `MProvider`, `Client` (OkHttp), `Document`/`Element` (Jsoup), `SharedPreferences`, `CryptoJS`, `Base64`, `unpackJs`, and Dart compatibility helpers.
- **Pluggable Networking:** Pass your own `OkHttpClient` for custom headers, proxies, or Cloudflare cookies.

---

## Quick Navigation

| Section | Topic |
| :--- | :--- |
| [[01. Introduction\|01-Introduction]] | What MangayomiKit is, use cases, platforms, languages, and content types |
| [[02. Architecture\|02-Architecture]] | System architecture, project structure, core components, and lifecycle |
| [[03. Installation & Setup\|03-Installation-and-Setup]] | Requirements, Gradle/Maven setup, Android & JVM integration |
| [[04. Extension Repository System\|04-Extension-Repository-System]] | Index formats (`index.json`, `anime_index.json`, `novel_index.json`) & `MangayomiRepoParser` |
| [[05. Extension Runtime & Language Conversion\|05-Extension-Runtime-and-Language-Conversion]] | QuickJS runtime, `MangayomiJsRuntime`, JS & Dart extensions, `DartToJsConverter` |
| [[06. Host API Bindings\|06-Host-API-Bindings]] | `MProvider`, `Client`, `Document`/`Element`, `SharedPreferences`, `CryptoJS`, filters |
| [[07. Extension System\|07-Extension-System]] | Extension structure, metadata, language IDs, Manga/Anime/Novel flows |
| [[08. Extension Management\|08-Extension-Management]] | `MangayomiKitManager`, install, discovery, caching, preferences, uninstall |
| [[09. Source API\|09-Source-API]] | `MangayomiSource` methods (`getPopular`, `search`, `getDetail`, `getPageList`, `getVideoList`, `getHtmlContent`) |
| [[10. Data Models & Types\|10-Data-Models-and-Types]] | `MangayomiManifest`, `MangayomiMediaItem`, `MangayomiMediaDetails`, `MangayomiPage`, `MangayomiVideo`, enums |
| [[11. Development & Testing\|11-Development-and-Testing]] | Building from source, debugging JS, testing Dart conversion & compatibility |
| [[12. Security & Limitations\|12-Security-and-Limitations]] | Runtime isolation, trust, network security, resource management, known limits |
| [[13. Tarin Integration\|13-Tarin-Integration]] | Integrating MangayomiKit into host apps like Tarin |
| [[14. References\|14-References]] | Repository, dependencies, commit history, changelog, Apache 2.0 license |

### Additional Guides
- [[Repo JSON Examples\|Repo-JSON-Examples]] · [[Ecosystem & Repos\|Ecosystem-and-Repos]] · [[API Reference\|API-Reference]] · [[Troubleshooting\|Troubleshooting]]
