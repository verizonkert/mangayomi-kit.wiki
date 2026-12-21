# 06. Repository System

## How Mangayomi Repositories Work

Mangayomi extension repositories are static JSON index files—commonly hosted on GitHub Raw or GitHub Pages—separated by media type:
- `index.json` — Manga extensions (`itemType: 0`, `isManga: true`)
- `anime_index.json` — Anime extensions (`itemType: 1`, `isManga: false`)
- `novel_index.json` — Light Novel extensions (`itemType: 2`, `isManga: false`)

Each entry in the JSON index is a manifest object whose `sourceCodeUrl` points to the raw `.js` (or `.dart`) extension script. See [[Repo JSON Examples|Repo-JSON-Examples]] for full annotated payloads.

## `MangayomiRepoParser`

`MangayomiRepoParser` handles both remote fetching (via a dedicated IPv4-first `OkHttpClient` with 8s connect / 12s read / 15s call timeouts) and offline JSON parsing:

- `fetchExtensions(repoUrl, itemType = null, includeDart = true)` — Fetches and parses a repo URL; returns `emptyList()` on network or HTTP failure (useful for resilient UIs loading multiple repos).
- `fetchExtensionsOrThrow(repoUrl, itemType = null, includeDart = true)` — Same as above, but throws on non-2xx HTTP status or network errors (useful when you want to display an error banner or retry).
- `fetchAllFromMallyd11(includeAnime = true, includeManga = true, includeNovel = true)` — Convenience helper that fetches `MALLYD11_ANIME_INDEX`, `MALLYD11_MANGA_INDEX`, and `MALLYD11_NOVEL_INDEX` and combines them.
- `parseIndex(rawJson, itemType = null, includeDart = true)` — Offline parser for raw JSON strings.

### Accepted JSON Shapes

`parseIndex` handles both standard Mangayomi arrays and wrapped objects:
- Top-level JSON array: `[ { ... }, { ... } ]`
- JSON object with `"extensions"`, `"sources"`, or `"data"` array
- Single JSON object `{ ... }`

## Filtering & Validation Rules

When `parseIndex` processes each entry:
1. **Language Filter:** Keeps entries where `sourceCodeLanguage == 1` (JS), and—when `includeDart = true` (the default)—also keeps `sourceCodeLanguage == 0` (Dart). Pass `includeDart = false` if you want strictly native JS extensions.
2. **Identity Validation:** Entries missing a non-blank `name` or having `id == 0L` are skipped.
3. **Media Type Inference & Filtering:** `itemType` defaults to `0` if `isManga == true`, otherwise `1`. If you pass `itemType = MangayomiItemType.MANGA` (or `ANIME` / `NOVEL`), only matching entries are returned; pass `null` to keep all types.

## Common Repository Pitfalls

- **HTTP errors / timeouts:** Use `fetchExtensionsOrThrow` during debugging to catch `HTTP 404` or `SocketTimeoutException` instead of silently getting `emptyList()`.
- **Broken `sourceCodeUrl` entries:** Some community index files accidentally point `sourceCodeUrl` to a directory (e.g., `.../javascript/`) instead of a `.js` file, or to a deleted branch. `MangayomiKitManager.installFromRemote` will throw an error when downloading those entries.
- **Duplicate IDs across repos:** If your app aggregates multiple repositories, deduplicate or namespace by `(repoUrl, manifest.id)` or keep the highest `version` before installing.
