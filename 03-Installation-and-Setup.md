## Requirements

- **JDK:** 17 or higher (`jvmToolchain(17)` is configured in `build.gradle.kts`).
- **Kotlin:** 2.x (library is compiled with Kotlin `2.4.21`, `kotlinx-coroutines-core:1.10.1`, `kotlinx-serialization-json:1.7.3`).
- **Android (optional):** `minSdk` 24+ if embedding into an Android app.

## Gradle Installation

### Option 1: GitHub Maven Repository (`mvn-repo`) — Recommended for Consumers

Add the `mvn-repo` branch of `verizonkert/mangayomi-kit` to your `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://raw.githubusercontent.com/verizonkert/mangayomi-kit/mvn-repo") }
    }
}
```

Then add the dependency in your module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.verizonkert:mangayomi-kit:0.1.0")
}
```

> **Why `api` dependencies matter:** `build.gradle.kts` exposes `kotlinx-coroutines-core` and `okhttp3:okhttp` as `api` dependencies so your app can pass its own `OkHttpClient` and call `suspend` functions without version conflicts.

### Option 2: Local Maven (`publishToMavenLocal`) — Recommended for Local Development

If you are modifying `mangayomi-kit` locally alongside your app, publish it to `~/.m2/repository`:

```bash
./gradlew publishToMavenLocal
```

Enable `mavenLocal()` in your app's `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        mavenLocal()
    }
}
```

And declare the same dependency:

```kotlin
dependencies {
    implementation("com.github.verizonkert:mangayomi-kit:0.1.0")
}
```

## Maven Configuration (`pom.xml`)

```xml
<dependency>
    <groupId>com.github.verizonkert</groupId>
    <artifactId>mangayomi-kit</artifactId>
    <version>0.1.0</version>
</dependency>
```

## Android Integration

1. **Network Permission:** Ensure `INTERNET` is declared in `AndroidManifest.xml`:
   ```xml
   <uses-permission android:name="android.permission.INTERNET" />
   ```
2. **Storage Directory:** Store installed extensions inside app-private internal storage so no external storage permissions are needed and extensions are cleaned up on app uninstall:
   ```kotlin
   val extensionsDir = File(context.filesDir, "mangayomi_extensions")
   val manager = MangayomiKitManager(extensionsDir, sharedOkHttpClient)
   ```
3. **Native Binaries:** `io.github.dokar3:quickjs-kt:1.1.0` bundles QuickJS JNI `.so` libraries for `arm64-v8a`, `armeabi-v7a`, `x86`, and `x86_64`.

## JVM Integration

On desktop or server JVMs, pass any writable `java.io.File` directory (e.g., `File("extensions/mangayomi")` or `Files.createTempDirectory(...).toFile()`). All `MangayomiRepoParser`, `MangayomiKitManager` install methods, and `MangayomiSource` methods are `suspend` functions, so call them from `runBlocking` or a `CoroutineScope`.

## End-to-End First Example

The snippet below demonstrates the complete lifecycle: fetching a repository index, installing an extension to disk, loading a cached `MangayomiSource`, browsing popular titles, and fetching chapter pages.

```kotlin
import com.mangayomikit.MangayomiItemType
import com.mangayomikit.MangayomiKitManager
import com.mangayomikit.MangayomiRepoParser
import kotlinx.coroutines.runBlocking
import java.io.File

fun main() = runBlocking {
    // 1. Initialize manager pointing to a writable directory
    val manager = MangayomiKitManager(File("extensions/mangayomi"))

    // 2. Fetch Manga extensions from a user-provided repo index URL (throws on network/HTTP errors)
    val mangaExts = MangayomiRepoParser.fetchExtensionsOrThrow(
        repoUrl = "https://example.com/mangayomi-extensions/index.json",
        itemType = MangayomiItemType.MANGA
    )

    // 3. Download and save manifest.json + extension.js to disk
    val installed = manager.installFromRemote(mangaExts.first())

    // 4. Create (or retrieve cached) MangayomiSource
    val source = manager.getOrLoadSource(installed)

    // 5. Execute extension methods
    val popular = source.getPopular(page = 1)
    println("Loaded ${popular.list.size} items from ${source.name}")

    val firstItem = popular.list.firstOrNull() ?: return@runBlocking
    val details = source.getDetail(firstItem.link)
    println("${details.name} (${details.parsedStatus()}) - ${details.chapters.size} chapters")

    val firstChapter = details.chapters.firstOrNull() ?: return@runBlocking
    val pages = source.getPageList(firstChapter.url)
    println("First chapter has ${pages.size} pages")
}
```
