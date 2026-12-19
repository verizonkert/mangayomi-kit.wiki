# mangayomi-kit Developer Wiki

`mangayomi-kit` is a lightweight **Kotlin/JVM & Android** library that lets your app fetch, install, and run **Mangayomi-compatible JavaScript extensions** (`DefaultExtension extends MProvider`) inside a sandboxed **QuickJS** runtime — without needing the Mangayomi app or Flutter.

---

## What You Get From This Kit

- **Zero-UI Core SDK:** Works in any Android app (Compose, Views) or plain Kotlin/JVM backend/CLI.
- **Repository Index Parser (`MangayomiRepoParser`):** Fetches and parses Mangayomi `index.json`, `anime_index.json`, and `novel_index.json` repositories, with optional filtering by type (`MANGA`, `ANIME`, `NOVEL`).
- **Disk Installer & Cache (`MangayomiKitManager`):** Installs, lists, caches, manages preferences, and uninstalls extensions in any `java.io.File` directory.
- **Sandboxed QuickJS Runtime (`MangayomiJsRuntime`):** Runs Mangayomi JS scripts with built-in `MProvider`, `Client` (OkHttp), `Document`/`Element` (Jsoup CSS + XPath), `SharedPreferences`, `CryptoJS`, and `unpackJs`.
- **Anti-Hotlink & Custom Networking:** Forward `source.getHeaders(...)` and per-page `headers` to your image/video player, or plug in your own `OkHttpClient` (with `CookieJar` / Cloudflare solver).

---

## All Supported Extension Types

| Media Type | `itemType` | Enum | What You Get From `MangayomiSource` |
| :--- | :--- | :--- | :--- |
| **Manga / Comics** | `0` | `MangayomiItemType.MANGA` | `getPopular`, `getLatestUpdates`, `search`, `getDetail`, `getPageList` (page image URLs + headers) |
| **Anime / Video** | `1` | `MangayomiItemType.ANIME` | `getPopular`, `getLatestUpdates`, `search`, `getDetail`, `getVideoList` (stream URLs, quality, headers, subtitles, audio tracks) |
| **Light Novels** | `2` | `MangayomiItemType.NOVEL` | `getPopular`, `getLatestUpdates`, `search`, `getDetail`, `getHtmlContent` (chapter HTML text) |

> **Language Support:** `mangayomi-kit` executes **JavaScript extensions (`sourceCodeLanguage == 1`)** only. Dart extensions (`sourceCodeLanguage == 0`) are automatically skipped by `MangayomiRepoParser`.

See [[Supported Extensions|Supported-Extensions]] for details on filtering, repo formats, and capabilities.

---

## Developer Workflow

1. **Fetch** a repo index → `MangayomiRepoParser.fetchExtensionsOrThrow(repoUrl)`
2. **Install** an extension → `manager.installFromRemote(manifest)`
3. **Load** the source → `val source = manager.getOrLoadSource(installed)`
4. **Browse / Search / Read** → `getPopular`, `getLatestUpdates`, `search`, `getDetail`, and `getPageList` / `getVideoList` / `getHtmlContent`

---

## Wiki Pages

- [[Supported Extensions|Supported-Extensions]] — All extension types, repo index formats, and what is/isn't supported
- [[Installation]] — Gradle setup (`mavenLocal`, GitHub `mvn-repo`) & Android permissions
- [[Quick Start|Quick-Start]] — Minimal working example
- [[Browse & Search|Browse-and-Search]] — Pagination, search, filters, and cover image headers
- [[Details & Reader|Details-and-Reader]] — Manga pages, Novel HTML, and Anime streams
- [[Extension Preferences|Extension-Preferences]] — Reading `getSourcePreferencesJson()` and saving settings
- [[Custom OkHttp & Cloudflare|Custom-OkHttp-and-Cloudflare]] — Custom `OkHttpClient`, `CookieJar`, and Cloudflare handling
- [[API Reference|API-Reference]] — Complete class, method, and model signatures
- [[JS Runtime & Shims|JS-Runtime-and-Shims]] — Built-in QuickJS host globals
- [[Troubleshooting]] — Common extension vs. kit errors
