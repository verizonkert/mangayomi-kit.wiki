# 09. Development

## Building from Source

```bash
# Compile & run unit/integration tests
./gradlew test

# Publish to local Maven (~/.m2/repository)
./gradlew publishToMavenLocal

# Publish to build/mvn-repo
./gradlew publishMavenPublicationToMvnRepoRepository
```

## Debugging JavaScript

All `console.log`, `console.info`, `console.warn`, and `console.error` calls inside JS extensions are forwarded to Kotlin stdout via `__m_log`:
```text
[MangayomiJS][INFO] ...
[MangayomiJS][ERROR] ...
```
JSON decoding errors in `MangayomiJsRuntime` log `[MangayomiJsRuntime] <method> decode failed: ...`.

## Adding Host Bindings

1. Register a Kotlin binding inside `MangayomiJsRuntime.bindHostApis(quickJs, lastHttpFailure)` using `quickJs.function(...)` or `quickJs.asyncFunction(...)`.
2. Expose or wrap it inside `HOST_SHIM_JS`.
3. Add a unit test in `src/test/kotlin/com/mangayomikit/MangayomiKitTest.kt`.

## Runtime & Compatibility Testing

`MangayomiKitTest.kt` tests:
- Offline `parseIndex` filtering (`sourceCodeLanguage == 1`, `itemType` mapping)
- QuickJS runtime shims (`Document`, `SharedPreferences`, `CryptoJS`, `String.prototype` helpers)
- Live repository fetches and extension execution against community indexes

## Dependency Management (`build.gradle.kts`)

- `org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.1`
- `org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3`
- `io.github.dokar3:quickjs-kt:1.1.0`
- `com.squareup.okhttp3:okhttp:4.12.0`
- `org.jsoup:jsoup:1.18.1`
- `org.json:json:20240303`
- `junit:junit:4.13.2` (test)

## Release Process

1. Update `version` in `build.gradle.kts` (currently `0.1.0`).
2. Run `./gradlew test` and `./gradlew publishMavenPublicationToMvnRepoRepository`.
3. Tag the release (e.g. `git tag -a v0.1.0 -m "Release v0.1.0"`).
