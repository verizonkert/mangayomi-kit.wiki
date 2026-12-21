# API Reference

All public classes live in package `com.mangayomikit`.

## `MangayomiRepoParser`

- `fetchExtensions(repoUrl: String, itemType: MangayomiItemType? = null, includeDart: Boolean = true): List<MangayomiManifest>`  
  Fetches a Mangayomi index JSON and returns JS (`sourceCodeLanguage == 1`) and Dart (`sourceCodeLanguage == 0`, when `includeDart = true`) extensions. Returns an empty list on network failure.
- `fetchExtensionsOrThrow(repoUrl: String, itemType: MangayomiItemType? = null, includeDart: Boolean = true): List<MangayomiManifest>`  
  Same as `fetchExtensions`, but throws on HTTP/network errors.
- `parseIndex(rawJson: String, itemType: MangayomiItemType? = null, includeDart: Boolean = true): List<MangayomiManifest>`  
  Parses an index JSON string offline.
- `fetchAllFromMallyd11(includeAnime: Boolean = true, includeManga: Boolean = true, includeNovel: Boolean = true): List<MangayomiManifest>`  
  Convenience helper for `MALLYD11_ANIME_INDEX`, `MALLYD11_MANGA_INDEX`, and `MALLYD11_NOVEL_INDEX`.

## `MangayomiKitManager(extensionsRoot: File, httpClient: OkHttpClient = MangayomiJsRuntime.defaultHttpClient)`

- `installExtension(manifest: MangayomiManifest, scriptContent: String): InstalledMangayomiExtension`
- `installFromRemote(manifest: MangayomiManifest): InstalledMangayomiExtension`
- `uninstallExtension(id: Long): Boolean`
- `listInstalled(): List<InstalledMangayomiExtension>`
- `getOrLoadSource(installed: InstalledMangayomiExtension): MangayomiSource`
- `setPreference(extensionId: Long, key: String, value: String?)`
- `getPreference(extensionId: Long, key: String): String?`

## `MangayomiSource`

- Properties: `id`, `name`, `lang`, `baseUrl`, `itemType`, `isNsfw`, `manifest`
- `suspend fun supportsLatest(): Boolean`
- `suspend fun getHeaders(url: String = ""): Map<String, String>`
- `suspend fun getPopular(page: Int = 1): MangayomiSearchPage`
- `suspend fun getLatestUpdates(page: Int = 1): MangayomiSearchPage`
- `suspend fun search(query: String, page: Int = 1, filtersJson: String = "[]"): MangayomiSearchPage`
- `suspend fun getDetail(url: String): MangayomiMediaDetails`
- `suspend fun getPageList(chapterUrl: String): List<MangayomiPage>`
- `suspend fun getVideoList(episodeUrl: String): List<MangayomiVideo>`
- `suspend fun getHtmlContent(chapterName: String, chapterUrl: String): String`
- `suspend fun getFilterListJson(): String`
- `suspend fun getSourcePreferencesJson(): String`

## Data Models

- `MangayomiItemType`: `MANGA(0)`, `ANIME(1)`, `NOVEL(2)`
- `MangayomiMediaStatus`: `ONGOING(0)`, `COMPLETED(1)`, `HIATUS(2)`, `CANCELED(3)`, `PUBLISHING_FINISHED(4)`, `UNKNOWN(5)`
- `MangayomiManifest`, `InstalledMangayomiExtension`
- `MangayomiSearchPage`, `MangayomiMediaItem`
- `MangayomiMediaDetails`, `MangayomiChapter`
- `MangayomiPage`, `MangayomiVideo`, `MangayomiTrack`
