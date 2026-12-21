# 14. References

---

## Repository

- **GitHub:** [https://github.com/verizonkert/mangayomi-kit](https://github.com/verizonkert/mangayomi-kit)
- **Wiki:** [https://github.com/verizonkert/mangayomi-kit/wiki](https://github.com/verizonkert/mangayomi-kit/wiki)

---

## Dependencies

Defined in `build.gradle.kts` (JVM Toolchain 17, Group `com.github.verizonkert`, Version `0.1.0`):

| Dependency | Version | Purpose |
| :--- | :--- | :--- |
| `org.jetbrains.kotlinx:kotlinx-coroutines-core` | `1.10.1` | `suspend` async API & IO dispatch |
| `org.jetbrains.kotlinx:kotlinx-serialization-json` | `1.7.3` | Manifest, repo index, and model JSON serialization |
| `io.github.dokar3:quickjs-kt` | `1.1.0` | Sandboxed QuickJS runtime for Kotlin/JVM & Android |
| `com.squareup.okhttp3:okhttp` | `4.12.0` | HTTP client for `Client` host bindings & repo fetching |
| `org.jsoup:jsoup` | `1.18.1` | HTML DOM parsing (`Document` / `Element` / CSS selectors) |
| `org.json:json` | `20240303` | Lightweight JSON helpers |
| `junit:junit` | `4.13.2` | Unit & live compatibility testing (`testImplementation`) |

---

## Commit History

Recent milestones on `main`:

- `59c8b04` — Add Dart extension (`sourceCodeLanguage == 0`) support via Dart-to-JS transpiler
- `74e9c86` — Seed `SharedPreferences` defaults from `getSourcePreferences()`
- `915c72b` — Add `fetchExtensionsOrThrow` to surface repo network errors
- `aacde3b` — Prefer IPv4 DNS and add `callTimeout` to `OkHttpClient`
- `0c439dc` — Update `README.md`
- `ed204dc` — Resolve relative URLs against `manifest.baseUrl` in `Client` HTTP requests
- `6a71437` — Include last HTTP 4xx/5xx context in JS runtime error messages
- `92f851d` — Add Apache 2.0 `LICENSE`
- `0b59d77` — Initial commit: `mangayomi-kit`

---

## Changelog

### `0.1.0`
- Initial Kotlin/JVM & Android QuickJS extension runtime (`MangayomiJsRuntime`, `MangayomiKitManager`, `MangayomiRepoParser`, `MangayomiSource`).
- Full Manga, Anime, and Novel API support (`getPopular`, `getLatestUpdates`, `search`, `getDetail`, `getPageList`, `getVideoList`, `getHtmlContent`, `getFilterList`, `getSourcePreferences`).
- Added `DartToJsConverter` and Dart compatibility shims for `sourceCodeLanguage == 0` extensions.
- Added `fetchExtensionsOrThrow`, IPv4-preferred DNS, relative URL resolution, and HTTP 4xx/5xx error enrichment.

---

## Licensing

`mangayomi-kit` is licensed under the **Apache License, Version 2.0** (`LICENSE`). See [https://www.apache.org/licenses/LICENSE-2.0.txt](https://www.apache.org/licenses/LICENSE-2.0.txt).
