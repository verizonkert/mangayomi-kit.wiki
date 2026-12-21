# 02. Installation & Setup

## Requirements

- **JDK:** 17+ (`jvmToolchain(17)`)
- **Kotlin:** 2.x (compiled with Kotlin `2.4.21`)
- **Android (if used in an Android app):** `minSdk` 24+

## Gradle Installation

### Option 1: Local Maven (`publishToMavenLocal`)

In the `mangayomi-kit` root directory:

```bash
./gradlew publishToMavenLocal
```

In your app's `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        mavenLocal()
    }
}
```

In your module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.verizonkert:mangayomi-kit:0.1.0")
}
```

### Option 2: GitHub Maven (`mvn-repo`)

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://raw.githubusercontent.com/verizonkert/mangayomi-kit/mvn-repo") }
    }
}
```

```kotlin
dependencies {
    implementation("com.github.verizonkert:mangayomi-kit:0.1.0")
}
```

## Maven Configuration

```xml
<dependency>
    <groupId>com.github.verizonkert</groupId>
    <artifactId>mangayomi-kit</artifactId>
    <version>0.1.0</version>
</dependency>
```

## Android Integration

1. Add `INTERNET` permission in `AndroidManifest.xml`:
   ```xml
   <uses-permission android:name="android.permission.INTERNET" />
   ```
2. Store extensions inside `File(context.filesDir, "mangayomi_extensions")`.
3. Note: `quickjs-kt` bundles native `.so` libraries for Android ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`).

## JVM Integration

Use any writable directory (`File("extensions/mangayomi")` or `Files.createTempDirectory(...)`). Call `suspend` functions from `runBlocking` or your coroutine scope.

## Initialization & First Extension

```kotlin
import com.mangayomikit.MangayomiItemType
import com.mangayomikit.MangayomiKitManager
import com.mangayomikit.MangayomiRepoParser
import java.io.File

suspend fun mainExample() {
    val manager = MangayomiKitManager(File("extensions/mangayomi"))

    val mangaExts = MangayomiRepoParser.fetchExtensionsOrThrow(
        "https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/main/index.json",
        itemType = MangayomiItemType.MANGA
    )

    val installed = manager.installFromRemote(mangaExts.first())
    val source = manager.getOrLoadSource(installed)

    val popular = source.getPopular(page = 1)
    println("Loaded ${popular.list.size} items from ${source.name}")
}
```
