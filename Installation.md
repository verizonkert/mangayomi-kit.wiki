# Installation

## Requirements

- **Java / JVM:** JDK 17+
- **Kotlin:** 2.x (library compiled with Kotlin `2.4.21`)
- **Android (optional):** `minSdk` 24+

## Option 1: Local Maven (`publishToMavenLocal`)

Clone `mangayomi-kit` and publish to your local Maven repository:

```bash
./gradlew publishToMavenLocal
```

Add `mavenLocal()` in `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        mavenLocal()
    }
}
```

Add the dependency in your module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.verizonkert:mangayomi-kit:0.1.0")
}
```

## Option 2: GitHub Maven Repository (`mvn-repo`)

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

## Android Permissions

Add `INTERNET` permission in `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```
