# Extension Preferences

Some Mangayomi extensions expose configurable settings (such as mirror domains, image quality, or title language) via `getSourcePreferences()`.

## 1. Read Available Preferences

```kotlin
val prefsJson: String = source.getSourcePreferencesJson()
```

`prefsJson` is a JSON array of Mangayomi preference objects (`listPreference`, `switchPreferenceCompat`, `editTextPreference`, `checkBoxPreference`).

## 2. Default Values

When an extension calls `new SharedPreferences().get(key)`, `mangayomi-kit` automatically falls back to the default value declared in `getSourcePreferences()` if you haven't overridden it yet.

## 3. Update a Preference from Your App

Use `MangayomiKitManager.setPreference` and `getPreference`:

```kotlin
// Save a user-selected value (e.g. "2" for English titles)
manager.setPreference(extensionId = source.id, key = "pref_title_lang", value = "2")

// Read it back in your UI
val current = manager.getPreference(extensionId = source.id, key = "pref_title_lang")

// Clear a preference (pass null)
manager.setPreference(extensionId = source.id, key = "pref_title_lang", value = null)
```

> **Note:** Preferences set on `MangayomiKitManager` are stored in memory per session. Persist them in Android `SharedPreferences` or DataStore if you want them to survive app restarts, and restore them via `manager.setPreference(...)` on startup.
