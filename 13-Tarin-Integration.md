## Integration Architecture

Host apps (such as **Tarin**) integrate `mangayomi-kit` as a headless scraper backend behind their own repository/source abstraction:

```text
Host App UI (Browse / Search / Reader / Player / Downloader)
   │
   ▼
Source Adapter (maps MangayomiSource -> Host App models)
   │
   ├── MangayomiRepoParser (fetches index.json / anime_index.json / novel_index.json)
   └── MangayomiKitManager (installs, caches, manages prefs, loads MangayomiSource)
          │
          ▼
       MangayomiJsRuntime (+ DartToJsConverter) -> OkHttpClient -> Remote Site
```

---

## Adding `MangayomiKit`

Add the `mvn-repo` repository (or `mavenLocal()`) and dependency in your app's Gradle config:

```kotlin
dependencies {
    implementation("com.github.verizonkert:mangayomi-kit:0.1.0")
}
```

---

## Repository Integration

Let users add any Mangayomi repository URL (`index.json`, `anime_index.json`, `novel_index.json`) and fetch manifests via:

```kotlin
val manifests = MangayomiRepoParser.fetchExtensionsOrThrow(
    repoUrl = userRepoUrl,
    itemType = null,      // or filter to MANGA / ANIME / NOVEL
    includeDart = true    // includes sourceCodeLanguage == 0 & 1
)
```

---

## Extension Runtime Integration

Initialize a single `MangayomiKitManager` with an app-private directory and your shared `OkHttpClient`:

```kotlin
val manager = MangayomiKitManager(
    extensionsRoot = File(context.filesDir, "mangayomi_extensions"),
    httpClient = appOkHttpClient
)
```

---

## Source Adapter

Wrap `MangayomiSource` in an adapter implementing your app's source interface:
- `getPopular(page)` / `getLatestUpdates(page)` / `search(query, page, filtersJson)` → catalog screens
- `getDetail(url)` → detail & chapter/episode list screen
- `getSourcePreferencesJson()` & `manager.setPreference(...)` → extension settings screen

---

## Data Model Mapping

| `mangayomi-kit` Model | Host App Concept | Key Fields |
| :--- | :--- | :--- |
| `MangayomiManifest` | Extension / Source metadata | `id`, `name`, `lang`, `baseUrl`, `parsedItemType`, `sourceCodeLanguage` |
| `MangayomiMediaItem` | Catalog / Search card | `name`, `link`, `imageUrl`, `description` |
| `MangayomiMediaDetails` | Title details | `name`, `author`, `artist`, `description`, `genre`, `parsedStatus()`, `chapters` |
| `MangayomiChapter` | Chapter / Episode | `name`, `url`, `chapterNumber`, `dateUpload`, `scanlator` |
| `MangayomiPage` | Manga reader page | `url`, `index`, `headers` |
| `MangayomiVideo` | Anime video stream | `url`, `quality`, `headers`, `subtitles`, `audios` |

---

## Reader Integration

- **Manga:** Call `source.getPageList(chapter.url)` and pass each `MangayomiPage.headers` (e.g., `Referer`) to your image loader (`Coil` / `Glide` / `OkHttp`).
- **Light Novels:** Call `source.getHtmlContent(chapter.name, chapter.url)` and render the sanitized HTML in your novel reader.
- **Anime:** Call `source.getVideoList(episode.url)` and pass `video.url`, `video.headers`, and `video.subtitles` to `ExoPlayer` / `Media3`.

---

## Downloader Integration

When downloading chapters or episodes offline:
1. Resolve pages (`getPageList`) or streams (`getVideoList`) via `MangayomiSource`.
2. Download each URL using `OkHttpClient` with the per-item `headers` map (`Referer`, `User-Agent`, `Cookie`) plus `source.getHeaders(itemUrl)` if `headers` is empty.

---

## Integration Limitations

- **Cloudflare / Anti-Bot:** `mangayomi-kit` does not embed a WebView; pass an `OkHttpClient` with a shared `CookieJar` populated by your app's WebView Cloudflare solver if needed.
- **Dart Extensions (`sourceCodeLanguage == 0`):** Best-effort transpilation via `DartToJsConverter`; native JS (`sourceCodeLanguage == 1`) has the highest compatibility.
