# MangayomiKit Wiki

**Technical Documentation & Developer Reference** for `mangayomi-kit` (`com.github.verizonkert:mangayomi-kit:0.1.0`).

`mangayomi-kit` is a standalone **Kotlin/JVM & Android** library for fetching, installing, and executing **Mangayomi-compatible JavaScript extensions** (`DefaultExtension extends MProvider`) inside a sandboxed **QuickJS** runtime (`quickjs-kt`).

## Documentation Index

| Section | Description |
| :--- | :--- |
| [[00. Introduction|00-Introduction]] | Overview, use cases, key features, platforms, and extension types |
| [[01. Architecture|01-Architecture]] | System architecture, project layout, runtime lifecycle, Kotlin–JS bridge |
| [[02. Installation & Setup|02-Installation-and-Setup]] | Requirements, Gradle/Maven setup, Android & JVM integration, first extension |
| [[03. JavaScript Runtime|03-JavaScript-Runtime]] | QuickJS integration, `MangayomiJsRuntime`, execution, error handling, limits |
| [[04. Host API Bindings|04-Host-API-Bindings]] | `MProvider`, `Client`, `Document`, `Element`, `SharedPreferences`, `CryptoJS`, helpers |
| [[05. Extension System|05-Extension-System]] | `DefaultExtension`, metadata, Manga, Anime, Novel extensions, compatibility |
| [[06. Repository System|06-Repository-System]] | Index formats (`index.json`, `anime_index.json`, `novel_index.json`), `MangayomiRepoParser` |
| [[07. Extension Management|07-Extension-Management]] | `MangayomiKitManager`, install/discover/load/cache/preferences/uninstall |
| [[08. Source API|08-Source-API]] | `MangayomiSource` methods (`getPopular`, `search`, `getDetail`, pages/videos/novels) |
| [[09. Development|09-Development]] | Building from source, debugging JS, adding host bindings, testing, releases |
| [[10. Integration & Research|10-Integration-and-Research]] | App integration (e.g., Tarina), data mapping, networking, security, performance, license |

## Additional References
- [[Repo JSON Examples|Repo-JSON-Examples]]
- [[Repos & Supported Apps|Ecosystem-and-Repos]]
