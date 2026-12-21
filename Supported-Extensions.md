# Supported Extensions

`mangayomi-kit` supports **all three Mangayomi media types** as long as the extension is written in **JavaScript** (`sourceCodeLanguage == 1`).

---

## 1. Extension Types (`MangayomiItemType`)

| Type | `itemType` Code | Enum | Content Returned |
| :--- | :--- | :--- | :--- |
| **Manga** | `0` | `MangayomiItemType.MANGA` | `List<MangayomiPage>` via `getPageList(chapterUrl)` |
| **Anime** | `1` | `MangayomiItemType.ANIME` | `List<MangayomiVideo>` via `getVideoList(episodeUrl)` |
| **Novel** | `2` | `MangayomiItemType.NOVEL` | `String` (HTML) via `getHtmlContent(chapterName, chapterUrl)` |

---

## 2. Filtering by Type vs. Showing All

You control which extension types your app loads using `MangayomiRepoParser`:

```kotlin
// Load ALL JavaScript extensions (Manga + Anime + Novel)
val all = MangayomiRepoParser.fetchExtensionsOrThrow(repoUrl, itemType = null)

// Load ONLY Manga extensions
val mangaOnly = MangayomiRepoParser.fetchExtensionsOrThrow(repoUrl, itemType = MangayomiItemType.MANGA)

// Load ONLY Anime extensions
val animeOnly = MangayomiRepoParser.fetchExtensionsOrThrow(repoUrl, itemType = MangayomiItemType.ANIME)

// Load ONLY Novel extensions
val novelOnly = MangayomiRepoParser.fetchExtensionsOrThrow(repoUrl, itemType = MangayomiItemType.NOVEL)
```

---

## 3. Repository Index Formats

`MangayomiRepoParser` accepts standard Mangayomi JSON index files:
- A top-level JSON array `[ { ... }, { ... } ]`
- Or an object wrapper containing `"extensions"`, `"sources"`, or `"data"`

Common index filenames in Mangayomi extension repos:
- `index.json` — Manga extensions
- `anime_index.json` — Anime extensions
- `novel_index.json` — Light Novel extensions

### Mangayomi JSON Schema & Version Compatibility

`mangayomi-kit` targets the **Mangayomi `appMinVerReq >= 0.5.0` JavaScript extension format** (`sourceCodeLanguage: 1`). Each entry in `index.json` / `anime_index.json` / `novel_index.json` follows this schema:

```json
[
  {
    "name": "Example Source",
    "id": 1234567890,
    "baseUrl": "https://example.com",
    "lang": "en",
    "typeSource": "single",
    "iconUrl": "https://example.com/icon.png",
    "dateFormat": "",
    "dateFormatLocale": "",
    "isNsfw": false,
    "hasCloudflare": false,
    "sourceCodeUrl": "https://raw.githubusercontent.com/.../example.js",
    "apiUrl": "",
    "version": "1.0.0",
    "isManga": true,
    "itemType": 0,
    "isFullData": false,
    "appMinVerReq": "0.5.0",
    "additionalParams": "",
    "sourceCodeLanguage": 1,
    "notes": ""
  }
]
```

| Field | Description |
| :--- | :--- |
| `version` | Extension script version (e.g. `"1.0.0"`) |
| `appMinVerReq` | Minimum Mangayomi app version required by the extension (e.g. `"0.5.0"`) |
| `itemType` | `0` = Manga, `1` = Anime, `2` = Novel |
| `sourceCodeLanguage` | `1` = JavaScript (supported), `0` = Dart (skipped) |
| `sourceCodeUrl` | Direct raw URL to the `.js` extension script |

See [[Repo JSON Examples|Repo-JSON-Examples]] for separate, full JSON examples for **Anime** (`anime_index.json`), **Manga** (`index.json`), and **Novel** (`novel_index.json`).

---

## 4. What Is Supported vs. Not Supported

| Feature | Supported? | Notes |
| :--- | :--- | :--- |
| **JavaScript extensions (`sourceCodeLanguage == 1`)** | Yes | Executed in QuickJS (`DefaultExtension extends MProvider`) |
| **Dart extensions (`sourceCodeLanguage == 0`)** | No | Automatically filtered out by `MangayomiRepoParser` |
| **Multi-language / NSFW / single-source JS** | Yes | Exposed via `manifest.lang`, `manifest.isNsfw`, etc. |
| **Custom HTTP headers / Cookies** | Yes | `source.getHeaders()`, `page.headers`, `video.headers`, or custom `OkHttpClient` |
| **Built-in WebView Cloudflare bypass** | No | Pass your own `OkHttpClient` with a `CookieJar` / WebView solver if needed |
