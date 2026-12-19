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

---

## 4. What Is Supported vs. Not Supported

| Feature | Supported? | Notes |
| :--- | :--- | :--- |
| **JavaScript extensions (`sourceCodeLanguage == 1`)** | Yes | Executed in QuickJS (`DefaultExtension extends MProvider`) |
| **Dart extensions (`sourceCodeLanguage == 0`)** | No | Automatically filtered out by `MangayomiRepoParser` |
| **Multi-language / NSFW / single-source JS** | Yes | Exposed via `manifest.lang`, `manifest.isNsfw`, etc. |
| **Custom HTTP headers / Cookies** | Yes | `source.getHeaders()`, `page.headers`, `video.headers`, or custom `OkHttpClient` |
| **Built-in WebView Cloudflare bypass** | No | Pass your own `OkHttpClient` with a `CookieJar` / WebView solver if needed |
