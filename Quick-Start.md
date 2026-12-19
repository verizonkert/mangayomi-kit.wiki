# Quick Start

## 1. Create a `MangayomiKitManager`

Point the manager to any writable directory for storing installed extension scripts and manifests:

```kotlin
import com.mangayomikit.MangayomiItemType
import com.mangayomikit.MangayomiKitManager
import com.mangayomikit.MangayomiRepoParser
import java.io.File

val manager = MangayomiKitManager(File("extensions/mangayomi"))
```

## 2. Fetch a Repository Index

Use `MangayomiRepoParser.fetchExtensionsOrThrow` (throws on network/HTTP errors) or `fetchExtensions` (returns an empty list on network errors):

```kotlin
val mangaExtensions = MangayomiRepoParser.fetchExtensionsOrThrow(
    repoUrl = "https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/main/index.json",
    itemType = MangayomiItemType.MANGA
)
```

## 3. Install & Load an Extension

```kotlin
val installed = manager.installFromRemote(mangaExtensions.first())
val source = manager.getOrLoadSource(installed)
```

## 4. Browse, Search, Details, and Content

```kotlin
// Browse & search
val popular = source.getPopular(page = 1)
val latest = source.getLatestUpdates(page = 1)
val searchResults = source.search("Solo", page = 1)

// Details & chapters/episodes
val firstItem = popular.list.first()
val details = source.getDetail(firstItem.link)
val firstChapter = details.chapters.first()

// Fetch content depending on source.itemType:
when (source.itemType) {
    MangayomiItemType.MANGA -> {
        val pages = source.getPageList(firstChapter.url)
        // Each page has page.url and page.headers
    }
    MangayomiItemType.ANIME -> {
        val videos = source.getVideoList(firstChapter.url)
        // Each video has video.url, video.quality, video.headers, video.subtitles
    }
    MangayomiItemType.NOVEL -> {
        val html = source.getHtmlContent(firstChapter.name, firstChapter.url)
    }
}
```
