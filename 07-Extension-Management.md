# 07. Extension Management

## `MangayomiKitManager`

`MangayomiKitManager` manages the on-disk storage, discovery, in-memory `MangayomiSource` caching, and preference state for installed extensions:

```kotlin
class MangayomiKitManager(
    private val extensionsRoot: File,
    private val httpClient: OkHttpClient = MangayomiJsRuntime.defaultHttpClient
)
```

- `extensionsRoot`: Any writable directory (e.g. `File(context.filesDir, "mangayomi_extensions")` on Android, or `File("extensions/mangayomi")` on JVM). Created automatically if it does not exist.
- `httpClient`: Shared `OkHttpClient` passed to every `MangayomiJsRuntime` created by `getOrLoadSource`. Passing your app's shared `OkHttpClient` lets all extensions reuse connection pools, interceptors, and Cloudflare `CookieJar`s.

## Disk Layout & Why It's Structured This Way

Each installed extension is stored in its own subdirectory `<extensionsRoot>/<manifest.id>/` containing two files:
- `manifest.json` — Pretty-printed `MangayomiManifest` JSON
- `extension.js` — Raw downloaded (or provided) script content

> **Why store both `manifest.json` and `extension.js` per ID?**
> 1. **Offline Discovery:** `listInstalled()` can reconstruct every `InstalledMangayomiExtension` from disk without network access.
> 2. **Clean Updates & Uninstalls:** Updating an extension overwrites its `<id>/` folder and invalidates `sourceCache[id]`; uninstalling simply deletes `<id>/` recursively.
> 3. **Original Script Preservation:** Even for Dart extensions (`sourceCodeLanguage == 0`), the original script is saved on disk and transpiled lazily at runtime, so improvements to `DartToJsConverter` apply automatically without re-downloading.

## Installing Extensions

```kotlin
// 1. Download script from manifest.sourceCodeUrl and save to disk
//    Supports sourceCodeLanguage == 1 (JS) and 0 (Dart)
val installed: InstalledMangayomiExtension = manager.installFromRemote(manifest)

// 2. Or install directly from an in-memory script string (e.g., bundled or local test)
val localInstalled = manager.installExtension(manifest, scriptContent)
```

`installFromRemote` validates that `manifest.sourceCodeLanguage` is `1` or `0` and `manifest.sourceCodeUrl` is non-blank before downloading.

## Discovering & Loading Extensions

```kotlin
// Scan <extensionsRoot> for valid installed extensions
val installedList: List<InstalledMangayomiExtension> = manager.listInstalled()

// Get a cached MangayomiSource (or create one if not yet cached)
val source: MangayomiSource = manager.getOrLoadSource(installed)
```

`MangayomiKitManager` stores loaded `MangayomiSource` instances in `sourceCache` (`ConcurrentHashMap<Long, MangayomiSource>`). Calling `installExtension` or `installFromRemote` for an existing ID removes the stale entry from `sourceCache` so the next `getOrLoadSource` picks up the new code.

## Managing Extension Preferences

```kotlin
// Set or update a preference
manager.setPreference(extensionId = source.id, key = "pref_title_lang", value = "2")

// Read a preference
val value: String? = manager.getPreference(extensionId = source.id, key = "pref_title_lang")

// Clear a preference (falls back to extension's getSourcePreferences() default)
manager.setPreference(extensionId = source.id, key = "pref_title_lang", value = null)
```

> **Important:** `preferencesCache` is an in-memory `ConcurrentHashMap<Long, ConcurrentHashMap<String, String>>` shared with `MangayomiJsRuntime`. To persist user-configured preferences across app restarts, save them in your app's database or Android `SharedPreferences` and re-apply them via `manager.setPreference(...)` at startup.

## Uninstalling Extensions

```kotlin
val removed: Boolean = manager.uninstallExtension(manifest.id)
```

This removes the cached `MangayomiSource` from `sourceCache`, clears its in-memory preferences from `preferencesCache`, and recursively deletes `<extensionsRoot>/<manifest.id>/`.
