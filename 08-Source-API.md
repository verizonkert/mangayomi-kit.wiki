# 08. Source API

## `MangayomiSource`

`MangayomiSource` is the primary high-level Kotlin API for interacting with a loaded extension. It wraps `MangayomiManifest` and `MangayomiJsRuntime`, exposing metadata properties and `suspend` methods.

### Metadata Properties
- `id: Long` — Unique extension ID
- `name: String` — Display name
- `lang: String` — ISO language code (e.g., `"en"`, `"all"`)
- `baseUrl: String` — Target site base URL
- `itemType: MangayomiItemType` — `MANGA`, `ANIME`, or `NOVEL`
- `isNsfw: Boolean` — NSFW flag from manifest
- `manifest: MangayomiManifest` — Full underlying manifest

---

## Catalog & Search Methods

```kotlin
val popular: MangayomiSearchPage = source.getPopular(page = 1)
val latest: MangayomiSearchPage = source.getLatestUpdates(page = 1)
val search: MangayomiSearchPage = source.search(query = "Solo", page = 1, filtersJson = "[]")
```

- `supportsLatest(): Boolean` — Check before showing a "Latest" tab; some extensions only implement `getPopular` and `search`.
- `getHeaders(url: String = ""): Map<String, String>` — Returns HTTP headers (such as `Referer`, `Origin`, or `User-Agent`) required by the extension's CDN. Always forward these headers to your image loader (Coil/Glide) or video player (ExoPlayer/Media3) when loading covers, pages, or streams.
- **Filter Injection in `search()`:** If you omit `filtersJson` (or pass `"[]"`), `MangayomiJsRuntime` automatically evaluates `__ext.getFilterList()` and passes the default filter array to `search()`. To apply user-selected filters, fetch `getFilterListJson()`, mutate the `state` fields in your UI, and pass the updated JSON string as `filtersJson`.

---

## Filters & Preferences Inspection

- `getFilterListJson(): String` — Returns the raw JSON array of filter definitions (`TextFilter`, `GroupFilter`, `CheckBoxFilter`, `SelectFilter`, etc.). Useful for dynamically rendering a filter sheet in your UI.
- `getSourcePreferencesJson(): String` — Returns the raw JSON array of extension settings (`listPreference`, `switchPreferenceCompat`, `editTextPreference`, `checkBoxPreference`). Pair this with `MangayomiKitManager.setPreference(...)` to build a per-extension settings screen.

---

## Details & Chapter / Episode Lists

```kotlin
val details: MangayomiMediaDetails = source.getDetail(url = item.link)
val chapters: List<MangayomiChapter> = details.chapters
val status: MangayomiMediaStatus = details.parsedStatus()
```

`parsedStatus()` maps the integer `status` code returned by the extension to `MangayomiMediaStatus`:
- `0` → `ONGOING`
- `1` → `COMPLETED`
- `2` → `HIATUS`
- `3` → `CANCELED`
- `4` → `PUBLISHING_FINISHED`
- `5` (or unknown) → `UNKNOWN`

---

## Media Content Methods

Use the method matching `source.itemType`:

```kotlin
when (source.itemType) {
    MangayomiItemType.MANGA -> {
        val pages: List<MangayomiPage> = source.getPageList(chapter.url)
        // Each MangayomiPage has: url, index, headers
    }
    MangayomiItemType.ANIME -> {
        val videos: List<MangayomiVideo> = source.getVideoList(episode.url)
        // Each MangayomiVideo has: url, quality, originalUrl, headers, subtitles, audios
    }
    MangayomiItemType.NOVEL -> {
        val html: String = source.getHtmlContent(chapter.name, chapter.url)
        // Raw HTML string for the chapter body
    }
}
```

> **Note on `getPageList` normalization:** Some JS extensions return `["https://..."]` (array of strings) while others return `[{ url: "https://...", headers: { ... } }]`. `MangayomiJsRuntime` normalizes both formats into `List<MangayomiPage>` with sequential `index` values.

---

## Response Models (`MangayomiModels.kt`)

| Model | Fields |
| :--- | :--- |
| `MangayomiSearchPage` | `list: List<MangayomiMediaItem>`, `hasNextPage: Boolean` |
| `MangayomiMediaItem` | `name`, `link`, `imageUrl`, `description: String?` |
| `MangayomiMediaDetails` | `name`, `imageUrl`, `description`, `author`, `artist`, `status`, `genre: List<String>`, `link`, `chapters: List<MangayomiChapter>` |
| `MangayomiChapter` | `name`, `url`, `dateUpload: String?`, `scanlator: String?`, `chapterNumber: Float?` |
| `MangayomiPage` | `url`, `index: Int`, `headers: Map<String, String>` |
| `MangayomiVideo` | `url`, `quality`, `originalUrl`, `headers: Map<String, String>`, `subtitles: List<MangayomiTrack>`, `audios: List<MangayomiTrack>` |
| `MangayomiTrack` | `file`, `label` |
