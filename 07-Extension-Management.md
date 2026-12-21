# 07. Extension Management

## `MangayomiKitManager`

`MangayomiKitManager(extensionsRoot: File, httpClient: OkHttpClient = MangayomiJsRuntime.defaultHttpClient)` manages the full lifecycle of extensions on disk.

## Downloading & Installing Extensions

```kotlin
// Download from manifest.sourceCodeUrl and save to <extensionsRoot>/<id>/
val installed: InstalledMangayomiExtension = manager.installFromRemote(manifest)

// Or install directly from a local JS string
val localInstalled = manager.installExtension(manifest, scriptContent)
```

Each installed extension is stored in `<extensionsRoot>/<manifest.id>/` with two files:
- `manifest.json`
- `extension.js`

## Discovering Extensions

```kotlin
val installedList: List<InstalledMangayomiExtension> = manager.listInstalled()
```

## Loading Extensions & Source Caching

```kotlin
val source: MangayomiSource = manager.getOrLoadSource(installed)
```

`MangayomiKitManager` caches loaded `MangayomiSource` instances in a `ConcurrentHashMap<Long, MangayomiSource>` (`sourceCache`) keyed by `manifest.id`. Re-installing an extension automatically invalidates its cached `MangayomiSource`.

## Extension Preferences

```kotlin
// Set or update a preference
manager.setPreference(extensionId = source.id, key = "pref_title_lang", value = "2")

// Read a preference
val value = manager.getPreference(extensionId = source.id, key = "pref_title_lang")

// Clear a preference
manager.setPreference(extensionId = source.id, key = "pref_title_lang", value = null)
```

## Uninstalling Extensions

```kotlin
val removed: Boolean = manager.uninstallExtension(manifest.id)
```

Removes the cached `MangayomiSource`, clears its in-memory preferences, and deletes `<extensionsRoot>/<id>/` recursively.
