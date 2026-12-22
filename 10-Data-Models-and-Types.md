All public models and enums live in `com.mangayomikit` (`MangayomiModels.kt` and `MangayomiSource.kt`).

---

## Quick Map of Models

| Group | Models |
| :--- | :--- |
| **Repositories & Installs** | `MangayomiManifest`, `InstalledMangayomiExtension` |
| **Browse & Search** | `MangayomiSearchPage`, `MangayomiMediaItem` |
| **Details & Chapters** | `MangayomiMediaDetails`, `MangayomiChapter` |
| **Pages, Videos & Novels** | `MangayomiPage`, `MangayomiVideo`, `MangayomiTrack` |
| **Enums** | `MangayomiItemType`, `MangayomiMediaStatus` |

---

## Repositories & Installs

### `MangayomiManifest`

Metadata parsed from repository index JSON (`index.json`, `anime_index.json`, `novel_index.json`) or embedded `mangayomiSources`:

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `Long` | *(required)* | Unique extension identifier |
| `name` | `String` | *(required)* | Display name of the extension |
| `baseUrl` | `String` | `""` | Base website URL |
| `lang` | `String` | `"en"` | Language code (`"en"`, `"all"`, `"tr"`, etc.) |
| `typeSource` | `String` | `"single"` | Source family (`"single"`, `"madara"`, etc.) |
| `iconUrl` | `String?` | `null` | Icon image URL |
| `isNsfw` | `Boolean` | `false` | Whether the source is 18+ / NSFW |
| `hasCloudflare` | `Boolean` | `false` | Whether the site commonly uses Cloudflare |
| `sourceCodeUrl` | `String` | `""` | Direct URL to `.js` or `.dart` script |
| `apiUrl` | `String` | `""` | Optional API endpoint URL |
| `version` | `String` | `"0.1.0"` | Extension script version |
| `isManga` | `Boolean` | `false` | Legacy manga flag |
| `itemType` | `Int` | `0` | `0` = Manga, `1` = Anime, `2` = Novel |
| `appMinVerReq` | `String` | `"0.5.0"` | Minimum Mangayomi app version required |
| `sourceCodeLanguage` | `Int` | `1` | `1` = JavaScript, `0` = Dart (`dart_eval`) |
| `parsedItemType` | `MangayomiItemType` | *(computed)* | Typed enum from `itemType` |

### `InstalledMangayomiExtension`

| Property | Type | Description |
| :--- | :--- | :--- |
| `manifest` | `MangayomiManifest` | Parsed extension metadata |
| `scriptContent` | `String` | Raw `.js` or `.dart` source saved on disk |
| `directoryPath` | `String` | Local directory path on disk |

---

## Browse & Search

### `MangayomiSearchPage`

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `list` | `List<MangayomiMediaItem>` | `emptyList()` | Result items for the current page |
| `hasNextPage` | `Boolean` | `false` | Whether more pages are available |

### `MangayomiMediaItem`

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `name` | `String` | `""` | Title name |
| `link` | `String` | `""` | Relative or full URL passed to `getDetail(url)` |
| `imageUrl` | `String` | `""` | Cover thumbnail URL |
| `description` | `String?` | `null` | Optional short synopsis |

---

## Details & Chapters

### `MangayomiMediaDetails`

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `name` | `String` | `""` | Title name |
| `imageUrl` | `String` | `""` | Full cover URL |
| `description` | `String` | `""` | Synopsis |
| `author` | `String` | `""` | Author name(s) |
| `artist` | `String` | `""` | Artist name(s) |
| `status` | `Int` | `5` (`UNKNOWN`) | Numeric status code (see `MangayomiMediaStatus`) |
| `genre` | `List<String>` | `emptyList()` | Genre/tag list |
| `link` | `String` | `""` | Canonical title URL |
| `chapters` | `List<MangayomiChapter>` | `emptyList()` | Chapters or episodes |

> Use `details.parsedStatus()` to convert `status` into `MangayomiMediaStatus`.

### `MangayomiChapter`

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `name` | `String` | `""` | Chapter or episode title |
| `url` | `String` | `""` | URL passed to `getPageList` / `getVideoList` / `getHtmlContent` |
| `dateUpload` | `String?` | `null` | Upload timestamp or date string |
| `scanlator` | `String?` | `null` | Optional scanlator / group |
| `chapterNumber` | `Float?` | `null` | Optional numeric chapter index |

---

## Pages, Videos & Novels

### `MangayomiPage` *(Manga)*

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `url` | `String` | *(required)* | Image URL |
| `index` | `Int` | `0` | 0-based page index |
| `headers` | `Map<String, String>` | `emptyMap()` | Required HTTP headers (e.g. `Referer`) |

### `MangayomiVideo` & `MangayomiTrack` *(Anime)*

| Model | Property | Type | Description |
| :--- | :--- | :--- | :--- |
| `MangayomiVideo` | `url` | `String` | Direct stream URL |
| `MangayomiVideo` | `quality` | `String` | Label (e.g. `"1080p"`, `"HLS"`) |
| `MangayomiVideo` | `originalUrl` | `String` | Fallback/original stream URL |
| `MangayomiVideo` | `headers` | `Map<String, String>` | Required playback headers |
| `MangayomiVideo` | `subtitles` | `List<MangayomiTrack>` | Attached subtitle tracks |
| `MangayomiVideo` | `audios` | `List<MangayomiTrack>` | Attached audio tracks |
| `MangayomiTrack` | `file` / `label` | `String` | Track URL and display label |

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
