## Repository

- **GitHub:** [https://github.com/verizonkert/mangayomi-kit](https://github.com/verizonkert/mangayomi-kit)
- **Wiki:** [https://github.com/verizonkert/mangayomi-kit/wiki](https://github.com/verizonkert/mangayomi-kit/wiki)

---

## API REFERENCE

- [[API Reference|API-Reference]]
- [[MangayomiKitManager|08-Extension-Management]]
- [[MangayomiJsRuntime|05-Extension-Runtime-and-Language-Conversion]]
- [[MangayomiRepoParser|04-Extension-Repository-System]]
- [[DartToJsConverter|05-Extension-Runtime-and-Language-Conversion]]
- [[MangayomiSource API|09-Source-API]]
- [[Host API Bindings|06-Host-API-Bindings]]
- [[Data Models Reference|10-Data-Models-and-Types]]
- [[Extension Metadata Reference|07-Extension-System]]
- [[Repository Format Reference|Repo-JSON-Examples]]
- [[JS Runtime & Shims|JS-Runtime-and-Shims]]

---

## EXAMPLES

- [[Quick Start|Quick-Start]]
- [[Installation|Installation]]
- [[Browse & Search|Browse-and-Search]]
- [[Details & Reader|Details-and-Reader]]
- [[Custom OkHttp & Cloudflare|Custom-OkHttp-and-Cloudflare]]
- [[Extension Preferences|Extension-Preferences]]

---

## ADDITIONAL RESOURCES

- [[Mangayomi Ecosystem & Repositories|Ecosystem-and-Repos]]
- [[Supported Extensions|Supported-Extensions]]
- [[Repository JSON Examples|Repo-JSON-Examples]]
- [[Security & Sandbox|12-Security-and-Limitations]]
- [[Troubleshooting|Troubleshooting]]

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

## Licensing

`mangayomi-kit` is licensed under the **Apache License, Version 2.0** (`LICENSE`). See [https://www.apache.org/licenses/LICENSE-2.0.txt](https://www.apache.org/licenses/LICENSE-2.0.txt).
