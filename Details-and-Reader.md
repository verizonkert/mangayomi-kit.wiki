# Details & Reader

After a user selects a `MangayomiMediaItem`, fetch its full metadata and chapter/episode list using `source.getDetail(item.link)`.

## 1. Fetching Details & Chapters

```kotlin
val details: MangayomiMediaDetails = source.getDetail(item.link)

println("Title: ${details.name}")
println("Author: ${details.author}")
println("Status: ${details.parsedStatus()}") // ONGOING, COMPLETED, HIATUS, CANCELED, UNKNOWN
println("Genres: ${details.genre}")
println("Chapters: ${details.chapters.size}")
```

## 2. Reading Manga Pages (`itemType == MANGA`)

```kotlin
val chapter = details.chapters.first()
val pages: List<MangayomiPage> = source.getPageList(chapter.url)

// Each MangayomiPage includes its own URL and optional per-page headers
pages.forEach { page ->
    val req = ImageRequest.Builder(context)
        .data(page.url)
        .apply {
            page.headers.forEach { (k, v) -> addHeader(k, v) }
        }
        .build()
    // Load req in Coil / Glide / downloader
}
```

## 3. Reading Light Novels (`itemType == NOVEL`)

```kotlin
val chapter = details.chapters.first()
val chapterHtml: String = source.getHtmlContent(chapter.name, chapter.url)

// Render in a WebView, or convert to plain/spanned text on Android:
val readableText = Html.fromHtml(chapterHtml, Html.FROM_HTML_MODE_COMPACT).toString().trim()
```

## 4. Playing Anime Streams (`itemType == ANIME`)

```kotlin
val episode = details.chapters.first()
val streams: List<MangayomiVideo> = source.getVideoList(episode.url)

val bestStream = streams.first()
// Pass bestStream.url + bestStream.headers + bestStream.subtitles to ExoPlayer / Media3
```
