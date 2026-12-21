# 10. Data Models & Types

All public models and enums live in `com.mangayomikit` (`MangayomiModels.kt` and `MangayomiSource.kt`).

---

## Extension Models

### `InstalledMangayomiExtension`

Represents an extension bundle stored on disk by `MangayomiKitManager`:

```kotlin
data class InstalledMangayomiExtension(
    val manifest: MangayomiManifest,
    val scriptContent: String,
    val directoryPath: String
)
```

---

## Repository Models

### `MangayomiManifest`

Metadata parsed from repository index JSON (`index.json`, `anime_index.json`, `novel_index.json`) or embedded `mangayomiSources`:

```kotlin
@Serializable
data class MangayomiManifest(
    val id: Long,
    val name: String,
    val baseUrl: String = "",
    val lang: String = "en",
    val typeSource: String = "single",
    val iconUrl: String? = null,
    val dateFormat: String = "",
    val dateFormatLocale: String = "",
    val isNsfw: Boolean = false,
    val hasCloudflare: Boolean = false,
    val sourceCodeUrl: String = "",
    val apiUrl: String = "",
    val version: String = "0.1.0",
    val isManga: Boolean = false,
    val itemType: Int = 0,
    val isFullData: Boolean = false,
    val appMinVerReq: String = "0.5.0",
    val additionalParams: String = "",
    val sourceCodeLanguage: Int = 1,
    val notes: String = "",
    val pkgPath: String = ""
) {
    val parsedItemType: MangayomiItemType
        get() = MangayomiItemType.fromCode(itemType)
}
```

---

## Manga, Chapter, Page & Video Models

### `MangayomiSearchPage` & `MangayomiMediaItem`

Returned by `getPopular(page)`, `getLatestUpdates(page)`, and `search(query, page, filters)`:

```kotlin
@Serializable
data class MangayomiSearchPage(
    val list: List<MangayomiMediaItem> = emptyList(),
    val hasNextPage: Boolean = false
)

@Serializable
data class MangayomiMediaItem(
    val name: String = "",
    val link: String = "",
    val imageUrl: String = "",
    val description: String? = null
)
```

### `MangayomiMediaDetails` & `MangayomiChapter`

Returned by `getDetail(url)`:

```kotlin
@Serializable
data class MangayomiMediaDetails(
    val name: String = "",
    val imageUrl: String = "",
    val description: String = "",
    val author: String = "",
    val artist: String = "",
    val status: Int = MangayomiMediaStatus.UNKNOWN.code,
    val genre: List<String> = emptyList(),
    val link: String = "",
    val chapters: List<MangayomiChapter> = emptyList()
) {
    fun parsedStatus(): MangayomiMediaStatus = MangayomiMediaStatus.fromCode(status)
}

@Serializable
data class MangayomiChapter(
    val name: String = "",
    val url: String = "",
    val dateUpload: String? = null,
    val scanlator: String? = null,
    val chapterNumber: Float? = null
)
```

### `MangayomiPage`

Returned by `getPageList(chapterUrl)` for Manga extensions:

```kotlin
@Serializable
data class MangayomiPage(
    val url: String,
    val index: Int = 0,
    val headers: Map<String, String> = emptyMap()
)
```

### `MangayomiVideo` & `MangayomiTrack`

Returned by `getVideoList(episodeUrl)` for Anime extensions:

```kotlin
@Serializable
data class MangayomiVideo(
    val url: String = "",
    val quality: String = "",
    val originalUrl: String = "",
    val headers: Map<String, String> = emptyMap(),
    val subtitles: List<MangayomiTrack> = emptyList(),
    val audios: List<MangayomiTrack> = emptyList()
)

@Serializable
data class MangayomiTrack(
    val file: String = "",
    val label: String = ""
)
```

---

## Filter Models

Extensions declare interactive search filters in `getFilterList()` using Mangayomi's JS/Dart filter constructors (`HeaderFilter`, `SeparatorFilter`, `TextFilter`, `CheckBoxFilter`, `TriStateFilter`, `SortFilter`, `SelectFilter`, `GroupFilter`), returned as JSON/typed filter lists and passed back to `search(query, page, filtersJson)`.

---

## Enums

### `MangayomiItemType`

| Value | Code | Description |
| :--- | :---: | :--- |
| `MANGA` | `0` | Manga / Manhwa / Manhua |
| `ANIME` | `1` | Anime / Video |
| `NOVEL` | `2` | Light Novel / Web Novel |

### `MangayomiMediaStatus`

| Value | Code |
| :--- | :---: |
| `ONGOING` | `0` |
| `COMPLETED` | `1` |
| `HIATUS` | `2` |
| `CANCELED` | `3` |
| `PUBLISHING_FINISHED` | `4` |
| `UNKNOWN` | `5` |
