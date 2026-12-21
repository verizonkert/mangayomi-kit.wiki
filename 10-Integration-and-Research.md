# 10. Integration & Research

## Integrating with Host Apps (e.g., Tarina)

`mangayomi-kit` is designed to sit cleanly alongside other extension kits (such as `aidoku-kit` or `seanime-kit`):
1. **Single Manager Instance:** Instantiate one `MangayomiKitManager` backed by app-private storage (`File(context.filesDir, "mangayomi_extensions")`) and your app's shared `OkHttpClient`.
2. **Persist User Preferences:** `MangayomiKitManager` keeps preferences in an in-memory `ConcurrentHashMap`. Persist user-edited extension settings in Room/DataStore/SharedPreferences and replay them via `manager.setPreference(extId, key, value)` on app startup.
3. **Forward Headers to Media Loaders:** Always pass `source.getHeaders(url)` (and per-item `MangayomiPage.headers` / `MangayomiVideo.headers`) to Coil, Glide, or ExoPlayer/Media3—many hosts return HTTP 403 without the expected `Referer` or `User-Agent`.

## Data Model Mapping

| MangayomiKit Model | Typical Host App Equivalent |
| :--- | :--- |
| `MangayomiMediaItem` | Catalog / Search Card (`title`, `url`, `coverUrl`, `description`) |
| `MangayomiMediaDetails` | Media Info (`author`, `artist`, `genre`, `status`, `chapters`) |
| `MangayomiChapter` | Chapter / Episode (`name`, `url`, `chapterNumber`, `scanlator`, `dateUpload`) |
| `MangayomiPage` | Reader Image (`url`, `headers`, `index`) |
| `MangayomiVideo` | Video Stream (`url`, `quality`, `originalUrl`, `headers`, `subtitles`, `audios`) |

## Networking, DNS & Cloudflare

- **IPv4-First DNS:** `MangayomiJsRuntime.defaultHttpClient` and `MangayomiRepoParser` sort `Inet4Address` ahead of `Inet6Address` in `OkHttpClient.dns`. This avoids multi-second IPv6 connection stalls on Android emulators and mobile networks with broken IPv6 routing.
- **Cloudflare & Anti-Bot Sites:** `mangayomi-kit` does not include a built-in WebView solver. For sites with `manifest.hasCloudflare == true` or HTTP 403/503 responses:
  1. Solve the challenge in an Android `WebView` to obtain `cf_clearance` cookies.
  2. Store those cookies in a shared `CookieJar` attached to the `OkHttpClient` passed into `MangayomiKitManager`.
  3. Ensure the `WebView` and `OkHttpClient` use the exact same `User-Agent` string, because Cloudflare binds `cf_clearance` to the `User-Agent`.

## Security Considerations

- **Sandboxed Execution:** Extensions run inside QuickJS with no access to `java.io.File`, `java.lang.Runtime`, or Android `Context`.
- **Network Trust:** Extensions *can* make arbitrary HTTP requests through `Client` (and read/write their own `preferencesStore`). Only install extensions from repositories you trust, and consider adding an OkHttp `Interceptor` if you want to restrict or log outbound domains.

## Performance Characteristics

- **Source Caching:** `MangayomiKitManager` caches `MangayomiSource` instances in `ConcurrentHashMap<Long, MangayomiSource>`, avoiding repeated disk reads of `manifest.json` and `extension.js`.
- **Bounded DOM Memory:** Each `MangayomiSource` call creates a fresh QuickJS context and frees its `domNodes` map upon completion, preventing memory leaks during long browsing sessions.

## Known Limitations

- **Best-Effort Dart Support:** `DartToJsConverter` handles common `dart_eval` patterns, but complex Dart-only libraries or edge-case syntax may fail compared to native JS (`sourceCodeLanguage == 1`).
- **No Built-in Cloudflare Solver:** Requires a host-app `WebView` + `CookieJar`.
- **In-Memory Preferences:** `MangayomiKitManager` does not write preferences to disk; the host app is responsible for persistence across restarts.

## Licensing

`mangayomi-kit` is licensed under the **Apache License 2.0** (see `LICENSE` in the repository root).
