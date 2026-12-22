## Building from Source

```bash
# Compile library and run tests
./gradlew test

# Build library JAR
./gradlew jar

# Publish to local Maven (~/.m2/repository)
./gradlew publishToMavenLocal

# Publish to build/mvn-repo
./gradlew publishMavenPublicationToMvnRepoRepository
```

---

## Development Environment

- **JDK:** 17 (`jvmToolchain(17)` in `build.gradle.kts`)
- **Kotlin:** `2.4.21` (with `kotlinx.serialization`)
- **Gradle:** `8.11.1` (wrapper included: `./gradlew` / `.\gradlew.bat`)
- **Android Sample:** `:android-sample` module (AGP `8.8.2`, Jetpack Compose)

---

## Debugging JavaScript

- QuickJS `console.log(...)` / `console.warn(...)` / `console.error(...)` output is printed directly to standard output.
- Runtime exceptions include the JS stacktrace and line number plus the last HTTP `4xx`/`5xx` status/URL if a network failure preceded the JS error.

---

## Testing Runtime

Offline and unit tests in `src/test/kotlin/com/mangayomikit/MangayomiKitTest.kt` verify:
- `MangayomiRepoParser.parseIndex` filtering (`sourceCodeLanguage`, `MangayomiItemType`, wrapper JSON objects)
- `MangayomiKitManager` install/uninstall/preferences lifecycle
- `MangayomiJsRuntime` execution of `MProvider` methods

---

## Testing Dart Conversion

Run the Dart transpiler and live `mangayomi-forked` Dart tests:
```bash
./gradlew :test --tests "com.mangayomikit.MangayomiKitTest.test dart extensions from mangayomi-forked" --info
```
For targeted inspection of failing transpiled lines, `MangayomiKitTest` prints the surrounding lines of `DartToJsConverter.convert(...)` output at the reported JS error line.

---

## Extension Compatibility Testing

Live repository tests validate real-world JS and Dart extensions across community repos (`Mallyd11`, `tympanicblock61`, `Swakshan`, `KR-42`, `mangayomi-forked`, `NicoBanjero`):
```bash
./gradlew :test --tests "com.mangayomikit.MangayomiKitTest.test all mangayomi-forked sources" --info
```

---

## Dependency Management

Dependencies are declared in `build.gradle.kts`:
- `kotlinx-coroutines-core:1.10.1`
- `kotlinx-serialization-json:1.7.3`
- `io.github.dokar3:quickjs-kt:1.1.0`
- `com.squareup.okhttp3:okhttp:4.12.0`
- `org.jsoup:jsoup:1.18.1`
- `org.json:json:20240303`
- `junit:junit:4.13.2` *(test only)*

---

## Release Process

1. Run offline and live tests (`./gradlew test`).
2. Bump `version` in `build.gradle.kts` if releasing a new version.
3. Publish artifacts (`./gradlew publishToMavenLocal` or `publishMavenPublicationToMvnRepoRepository`).
4. Create an annotated Git tag (e.g., `git tag -a v0.1.0 -m "..."`) and push (`git push origin v0.1.0`).
5. Create a GitHub Release from the tag with release notes.
