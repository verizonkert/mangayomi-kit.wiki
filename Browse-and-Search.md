# Browse & Search

Once you have a `MangayomiSource`, you can browse **Popular**, **Latest**, and **Search** results with pagination.

## 1. Paginated Browsing

```kotlin
// Page 1 of Popular
val popularPage = source.getPopular(page = 1)
val items: List<MangayomiMediaItem> = popularPage.list
val canLoadMore: Boolean = popularPage.hasNextPage

// Page 1 of Latest Updates (check supportsLatest() first if needed)
if (source.supportsLatest()) {
    val latestPage = source.getLatestUpdates(page = 1)
}
```

## 2. Searching

```kotlin
// Search with default extension filters
val searchPage = source.search(query = "Solo Leveling", page = 1)

// Or inspect available filters as JSON
val filtersJson = source.getFilterListJson()
```

> **Tip:** If you omit `filtersJson`, `mangayomi-kit` automatically calls `getFilterList()` inside the JS extension (falling back to `[]` if not implemented).

## 3. Loading Cover Images (Anti-Hotlink Headers)

Many sources block image requests that lack a `Referer`, `Cookie`, or `User-Agent`. Always fetch `source.getHeaders(source.baseUrl)` once per source and attach them to your image loader (e.g. **Coil**):

```kotlin
val headers = source.getHeaders(source.baseUrl)

val imageRequest = ImageRequest.Builder(context)
    .data(item.imageUrl)
    .apply {
        headers.forEach { (key, value) -> addHeader(key, value) }
        if (headers.keys.none { it.equals("User-Agent", ignoreCase = true) }) {
            addHeader("User-Agent", "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36")
        }
    }
    .build()
```
