All public classes live in package `com.mangayomikit`.

---

## Quick Map of Public API

| Component | Responsibility | Page |
| :--- | :--- | :--- |
| `MangayomiRepoParser` | Fetch & parse remote or offline repo JSON indexes | [[04. Extension Repository System\|04-Extension-Repository-System]] |
| `MangayomiKitManager` | Install, discover, cache, preferences, and uninstall | [[08. Extension Management\|08-Extension-Management]] |
| `MangayomiSource` | Unified `suspend` API for Manga, Anime, and Novels | [[09. Source API\|09-Source-API]] |
| `MangayomiJsRuntime` | Isolated QuickJS execution engine & host shims | [[05. Extension Runtime & Language Conversion\|05-Extension-Runtime-and-Language-Conversion]] |
| `DartToJsConverter` | Best-effort `dart_eval` (`sourceCodeLanguage == 0`) transpiler | [[05. Extension Runtime & Language Conversion\|05-Extension-Runtime-and-Language-Conversion]] |
| `MangayomiModels` | Manifest, media, chapter, page, video, and enum types | [[10. Data Models & Types\|10-Data-Models-and-Types]] |

---

## `MangayomiRepoParser`

| Method | Parameters | Returns | Notes |
| :--- | :--- | :--- | :--- |
| `fetchExtensions` | `repoUrl: String`, `itemType: MangayomiItemType? = null`, `includeDart: Boolean = true` | `List<MangayomiManifest>` | Returns `emptyList()` on network failure |
| `fetchExtensionsOrThrow` | `repoUrl: String`, `itemType: MangayomiItemType? = null`, `includeDart: Boolean = true` | `List<MangayomiManifest>` | Throws on HTTP or network errors |
| `parseIndex` | `rawJson: String`, `itemType: MangayomiItemType? = null`, `includeDart: Boolean = true` | `List<MangayomiManifest>` | Parses an index JSON string offline |

---

## `MangayomiKitManager`

Construct with `MangayomiKitManager(extensionsRoot: File, httpClient: OkHttpClient = MangayomiJsRuntime.defaultHttpClient)`.

| Method | Parameters | Returns | Notes |
| :--- | :--- | :--- | :--- |
| `installExtension` | `manifest: MangayomiManifest`, `scriptContent: String` | `InstalledMangayomiExtension` | Saves manifest & script to disk |
| `installFromRemote` | `manifest: MangayomiManifest` | `InstalledMangayomiExtension` | Downloads `sourceCodeUrl` & installs (`JS` or `Dart`) |
| `uninstallExtension` | `id: Long` | `Boolean` | Removes extension directory & cached state |
| `listInstalled` | *(none)* | `List<InstalledMangayomiExtension>` | Scans `extensionsRoot` for installed extensions |
| `getOrLoadSource` | `installed: InstalledMangayomiExtension` | `MangayomiSource` | Returns cached or newly loaded source |
| `setPreference` | `extensionId: Long`, `key: String`, `value: String?` | `Unit` | Persists per-extension preference |
| `getPreference` | `extensionId: Long`, `key: String` | `String?` | Reads per-extension preference |

---

## `MangayomiSource`

Properties: `id: Long`, `name: String`, `lang: String`, `baseUrl: String`, `itemType: MangayomiItemType`, `isNsfw: Boolean`, `manifest: MangayomiManifest`.

| Method | Parameters | Returns | Content Type |
| :--- | :--- | :--- | :--- |
| `supportsLatest` | *(none)* | `Boolean` | All |
| `getHeaders` | `url: String = ""` | `Map<String, String>` | All |
| `getPopular` | `page: Int = 1` | `MangayomiSearchPage` | All |
| `getLatestUpdates` | `page: Int = 1` | `MangayomiSearchPage` | All |
| `search` | `query: String`, `page: Int = 1`, `filtersJson: String = "[]"` | `MangayomiSearchPage` | All |
| `getDetail` | `url: String` | `MangayomiMediaDetails` | All |
| `getPageList` | `url: String` | `List<MangayomiPage>` | Manga (`0`) |
| `getVideoList` | `url: String` | `List<MangayomiVideo>` | Anime (`1`) |
| `getHtmlContent` | `name: String`, `url: String` | `String` | Novel (`2`) |
| `getFilterListJson` | *(none)* | `String` | All |
| `getSourcePreferencesJson` | *(none)* | `String` | All |
