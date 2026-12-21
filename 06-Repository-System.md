# 06. Repository System

## Repository Architecture

Mangayomi repositories host static JSON index files (`index.json`, `anime_index.json`, `novel_index.json`) containing arrays of extension manifests with `sourceCodeUrl` pointing to raw `.js` files.

## Repository Index Format

`MangayomiRepoParser.parseIndex(rawJson, itemType)` accepts:
- A top-level JSON array `[ { ... }, ... ]`
- Or a JSON object containing `"extensions"`, `"sources"`, or `"data"`

See [[Repo JSON Examples|Repo-JSON-Examples]] for full examples of `anime_index.json`, `index.json`, and `novel_index.json`.

## `MangayomiRepoParser`

- `fetchExtensions(repoUrl, itemType = null)` — Fetches and parses a repo URL; returns `emptyList()` on network failure.
- `fetchExtensionsOrThrow(repoUrl, itemType = null)` — Same as above, but throws on HTTP `!= 2xx` or network timeout.
- `fetchAllFromMallyd11(includeAnime, includeManga, includeNovel)` — Convenience helper for `MALLYD11_ANIME_INDEX`, `MALLYD11_MANGA_INDEX`, and `MALLYD11_NOVEL_INDEX`.
- `parseIndex(rawJson, itemType = null)` — Offline JSON parser.

## `index.json`, `anime_index.json`, `novel_index.json`

- `index.json` — Typically Manga (`itemType: 0`, `isManga: true`)
- `anime_index.json` — Typically Anime (`itemType: 1`, `isManga: false`)
- `novel_index.json` — Typically Light Novels (`itemType: 2`, `isManga: false`)

## Extension Filtering

1. **Language Filter (Automatic):** Entries where `sourceCodeLanguage != 1` (e.g. Dart `0`) are always excluded.
2. **Type Filter (Optional):** Pass `MangayomiItemType.MANGA`, `ANIME`, or `NOVEL` to `itemType`, or `null` to keep all types.

## Repository Errors

- **HTTP errors / timeouts:** Use `fetchExtensionsOrThrow` to surface errors like `HTTP 404` or `SocketTimeoutException`.
- **Broken `sourceCodeUrl`:** Some community repos list folder URLs (e.g. `.../javascript/`) instead of `.js` files; `installFromRemote` will throw when downloading the script fails.
