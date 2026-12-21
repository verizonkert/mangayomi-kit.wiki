# 10. Integration & Research

## Integrating with Tarina / Host Apps

`mangayomi-kit` follows the same manager/source pattern as `seanime-kit` and `aidoku-kit`:
- Instantiate one `MangayomiKitManager` backed by app-private storage (`File(context.filesDir, "mangayomi_extensions")`) and your app's shared `OkHttpClient`.
- Map `MangayomiMediaItem`, `MangayomiMediaDetails`, `MangayomiChapter`, and `MangayomiPage` / `MangayomiVideo` into your app's domain models.

## Extension Repository Compatibility

See [[Repos & Supported Apps|Ecosystem-and-Repos]] for active Mangayomi forks (`mangayomi-f`), community repositories, and compatible apps (`AnymeX`, `Azyx`, `Dartotsu`, etc.).

## Data Model Mapping

| MangayomiKit Model | Typical App Equivalent |
| :--- | :--- |
| `MangayomiMediaItem` | Catalog / Search Card (`title`, `url`, `coverUrl`) |
| `MangayomiMediaDetails` | Media Info (`author`, `artist`, `genre`, `status`, `chapters`) |
| `MangayomiChapter` | Chapter / Episode (`name`, `url`, `chapterNumber`, `scanlator`) |
| `MangayomiPage` | Reader Image (`url`, `headers`, `index`) |
| `MangayomiVideo` | Video Stream (`url`, `quality`, `headers`, `subtitles`, `audios`) |

## Network Compatibility

- `defaultHttpClient` sorts IPv4 (`Inet4Address`) ahead of IPv6 during DNS lookup to prevent IPv6 timeout stalls on Android emulators and mobile networks.
- Pass your own `OkHttpClient` with a `CookieJar` and matching `User-Agent` to share Cloudflare clearance cookies from a WebView.

## Security Considerations

- Extensions run in a sandboxed QuickJS environment with no filesystem or Android Context access.
- Network requests go through your configured `OkHttpClient` (`Client`). Only install extensions from repositories you trust.

## Performance

- `MangayomiKitManager` caches loaded `MangayomiSource` instances in memory.
- Each `MangayomiSource` call creates an isolated QuickJS context and frees its DOM node map on completion, keeping memory bounded.

## Known Limitations

- **No Dart execution:** Dart extensions (`sourceCodeLanguage == 0`) are ignored.
- **No built-in Cloudflare solver:** Sites returning HTTP 403/503 challenges require a custom `OkHttpClient` / WebView `CookieJar`.
- **In-memory preferences:** `MangayomiKitManager.setPreference` stores values in memory; persist them in your app's database/SharedPreferences across app restarts.

## Licensing

`mangayomi-kit` is licensed under the **Apache License 2.0** (`LICENSE`).
