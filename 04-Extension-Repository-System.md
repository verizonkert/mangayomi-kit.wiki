## Repository Overview

Mangayomi extension repositories are static JSON index files — commonly hosted on GitHub Raw or GitHub Pages — separated by media type. `mangayomi-kit` has **no hardcoded repository URLs**; repositories are fetched only from URLs supplied by the caller or user.

---

## Repository Index Structure

`MangayomiRepoParser.parseIndex` accepts:
- A top-level JSON array: `[ { ... }, { ... } ]`
- A JSON object wrapper containing `"extensions"`, `"sources"`, or `"data"`
- A single JSON object: `{ ... }`

Each entry describes one extension (`id`, `name`, `baseUrl`, `lang`, `sourceCodeUrl`, `itemType`, `sourceCodeLanguage`, `version`, `appMinVerReq`, `isNsfw`, `hasCloudflare`). See [[Repo JSON Examples|Repo-JSON-Examples]] for full annotated payloads.

---

## Manga Index

- **Typical filename:** `index.json` (or `MangaIndex.json`)
- **Fields:** `itemType: 0` (`MangayomiItemType.MANGA`), `isManga: true`
- **Script URL:** Points to a `.js` (`sourceCodeLanguage: 1`) or `.dart` (`sourceCodeLanguage: 0`) manga scraper implementing `getPageList(url)`.

---

## Anime Index

- **Typical filename:** `anime_index.json`
- **Fields:** `itemType: 1` (`MangayomiItemType.ANIME`), `isManga: false`
- **Script URL:** Points to a `.js` or `.dart` anime scraper implementing `getVideoList(url)`.

---

## Novel Index

- **Typical filename:** `novel_index.json` (or `NovelIndex.json`)
- **Fields:** `itemType: 2` (`MangayomiItemType.NOVEL`), `isManga: false`
- **Script URL:** Points to a `.js` or `.dart` novel scraper implementing `getHtmlContent(name, url)`.

---

## `MangayomiRepoParser`

Uses an IPv4-first `OkHttpClient` (`8s` connect / `12s` read / `15s` call timeouts):

| Method | Behavior on Error |
| :--- | :--- |
| `fetchExtensions(repoUrl, itemType = null, includeDart = true)` | Returns `emptyList()` on network or HTTP error |
| `fetchExtensionsOrThrow(repoUrl, itemType = null, includeDart = true)` | Throws on non-2xx HTTP status or network error |
| `parseIndex(rawJson, itemType = null, includeDart = true)` | Offline parser for raw JSON strings |

---

## Language Filtering

Controlled by `includeDart: Boolean = true`:
- `includeDart = true` *(default)*: Includes both **JavaScript (`sourceCodeLanguage == 1`)** and **Dart (`sourceCodeLanguage == 0`)** extensions.
- `includeDart = false`: Returns **only native JavaScript (`sourceCodeLanguage == 1`)** extensions and skips Dart entries.
- Entries with blank `sourceCodeUrl` are always skipped.

---

## Content Type Filtering

Controlled by `itemType: MangayomiItemType? = null`:
- `null` *(default)*: Returns all media types (`MANGA`, `ANIME`, `NOVEL`).
- `MangayomiItemType.MANGA` (`0`), `MangayomiItemType.ANIME` (`1`), or `MangayomiItemType.NOVEL` (`2`): Filters entries to that specific content type.
