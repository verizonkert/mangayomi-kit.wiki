# 08. Source API

## Source Interface (`MangayomiSource`)

`MangayomiSource` wraps `MangayomiManifest` and `MangayomiJsRuntime` with `suspend` Kotlin methods:
- Properties: `id: Long`, `name: String`, `lang: String`, `baseUrl: String`, `itemType: MangayomiItemType`, `isNsfw: Boolean`, `manifest: MangayomiManifest`

## Popular, Latest, and Search

```kotlin
val popular: MangayomiSearchPage = source.getPopular(page = 1)
val latest: MangayomiSearchPage = source.getLatestUpdates(page = 1)
val search: MangayomiSearchPage = source.search(query = "Solo", page = 1, filtersJson = "[]")
```

- `supportsLatest(): Boolean`
- `getHeaders(url: String = ""): Map<String, String>` — Forward these headers to your image/video loader.

## Filters & Preferences JSON

- `getFilterListJson(): String` — Raw JSON array of filter definitions.
- `getSourcePreferencesJson(): String` — Raw JSON array of source preference definitions.

## Details & Chapter Lists

```kotlin
val details: MangayomiMediaDetails = source.getDetail(url = item.link)
val chapters: List<MangayomiChapter> = details.chapters
```

`details.parsedStatus()` maps integer `status` (`0`..`5`) to `MangayomiMediaStatus` (`ONGOING`, `COMPLETED`, `HIATUS`, `CANCELED`, `PUBLISHING_FINISHED`, `UNKNOWN`).

## Page Lists, Video Lists, and Novel Content

```kotlin
// Manga (itemType == MANGA)
val pages: List<MangayomiPage> = source.getPageList(chapter.url)

// Anime (itemType == ANIME)
val videos: List<MangayomiVideo> = source.getVideoList(episode.url)

// Novel (itemType == NOVEL)
val html: String = source.getHtmlContent(chapter.name, chapter.url)
```

## Response Models (`MangayomiModels.kt`)

- `MangayomiSearchPage(list: List<MangayomiMediaItem>, hasNextPage: Boolean)`
- `MangayomiMediaItem(name, link, imageUrl, description)`
- `MangayomiMediaDetails(name, imageUrl, description, author, artist, status, genre, link, chapters)`
- `MangayomiChapter(name, url, dateUpload, scanlator, chapterNumber)`
- `MangayomiPage(url, index, headers)`
- `MangayomiVideo(url, quality, originalUrl, headers, subtitles, audios)`
- `MangayomiTrack(file, label)`
