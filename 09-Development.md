# 09. Development

## Building & Publishing from Source

```bash
# Compile & run unit and integration tests
./gradlew test

# Publish to local Maven (~/.m2/repository) for local app testing
./gradlew publishToMavenLocal

# Publish to build/mvn-repo (for the GitHub mvn-repo branch)
./gradlew publishMavenPublicationToMvnRepoRepository
```

`build.gradle.kts` also configures `withSourcesJar()` and `withJavadocJar()` so consumers get source navigation and KDoc tooltips in Android Studio / IntelliJ IDEA.

## Debugging JavaScript Extensions

1. **Console Output:** All `console.log`, `console.info`, `console.warn`, and `console.error` calls inside JS extensions are forwarded via `__m_log` to Kotlin stdout:
   ```text
   [MangayomiJS][INFO] ...
   [MangayomiJS][WARN] ...
   [MangayomiJS][ERROR] ...
   ```
2. **Decode Warnings:** If an extension returns malformed JSON or unexpected types, `MangayomiJsRuntime` logs `[MangayomiJsRuntime] <method> decode failed: ...` before returning a safe default.
3. **HTTP + JS Stacktraces:** When an extension crashes after an HTTP `>= 400` response, the thrown `RuntimeException` includes both the HTTP status/URL and the QuickJS stacktrace.

## Adding New Host Bindings

If an extension relies on a global API or helper not yet in `MangayomiJsRuntime`:
1. **Native Kotlin bridge (if JVM/network/crypto is needed):** Register a synchronous `quickJs.function("__m_...")` or suspending `quickJs.asyncFunction("__m_...")` inside `MangayomiJsRuntime.bindHostApis(quickJs, lastHttpFailure)`.
2. **JS shim:** Expose or wrap it inside `HOST_SHIM_JS` (e.g., as a method on `Element`, `CryptoJS`, or a global function).
3. **Dart support (if applicable):** If Dart extensions also use it, check whether `DartToJsConverter.kt` needs a syntax rewrite rule or `HOST_SHIM_JS` needs a Dart-named alias.
4. **Tests:** Add a unit test in `src/test/kotlin/com/mangayomikit/MangayomiKitTest.kt`.

## Test Suite (`MangayomiKitTest.kt`)

The test suite covers:
- **Offline index parsing:** `parseIndex` filtering for `sourceCodeLanguage == 1` vs. `includeDart = true/false` and `MangayomiItemType` mapping.
- **QuickJS runtime shims:** End-to-end mock `DefaultExtension` verifying `Document`, `Element`, `SharedPreferences`, `CryptoJS.SHA256`, `String.prototype.substringBetween`, `getDetail`, and `getPageList` normalization.
- **Live repository & Dart transpilation tests:** Fetching from `Mallyd11/mangayomi-anime-extensions` and `mangayomi-forked/mangayomi-extensions` to validate real-world compatibility.

## Dependencies (`build.gradle.kts`)

| Dependency | Purpose |
| :--- | :--- |
| `kotlinx-coroutines-core:1.10.1` (`api`) | `suspend` APIs and `Dispatchers.IO` execution |
| `kotlinx-serialization-json:1.7.3` | Manifest & response JSON serialization |
| `io.github.dokar3:quickjs-kt:1.1.0` | Cross-platform QuickJS engine (JVM + Android JNI) |
| `okhttp3:okhttp:4.12.0` (`api`) | HTTP client, redirects, and custom DNS |
| `jsoup:1.18.1` | HTML parsing, CSS selectors, and XPath queries |
| `org.json:json:20240303` | Flexible `JSONObject`/`JSONArray` parsing for repo indexes & bridges |
| `junit:junit:4.13.2` (`test`) | Unit and integration testing |

## Release Process

1. Update `version` in `build.gradle.kts` (currently `0.1.0`).
2. Run `./gradlew test` and `./gradlew publishMavenPublicationToMvnRepoRepository`.
3. Tag the release (e.g., `git tag -a v0.1.0 -m "Release v0.1.0"`).
