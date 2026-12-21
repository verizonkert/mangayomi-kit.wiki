# 01. Architecture

## System Architecture

```text
+---------------------------------------------------------------+
| Host Application (Android App / JVM App / CLI)                |
+-------------------------------+-------------------------------+
                                |
                                v
+---------------------------------------------------------------+
| MangayomiRepoParser   | MangayomiKitManager | MangayomiSource |
| (Fetch & Parse Index) | (Disk I/O & Cache)  | (Typed Kotlin)  |
+-----------------------+---------------------+-----------------+
                                              |
                                              v
+---------------------------------------------------------------+
| MangayomiJsRuntime (QuickJS + Host Shims)                     |
|  - MProvider, Client -> OkHttpClient (IPv4-first DNS)         |
|  - Document / Element -> Jsoup (CSS + XPath)                  |
|  - SharedPreferences -> ConcurrentHashMap + Defaults          |
|  - CryptoJS -> javax.crypto / MessageDigest / Mac             |
+---------------------------------------------------------------+
```

## Project Structure

- `build.gradle.kts` — Kotlin/JVM 17 library build + `maven-publish`
- `src/main/kotlin/com/mangayomikit/`:
  - `MangayomiModels.kt` — Data classes and enums (`MangayomiManifest`, `MangayomiItemType`, `MangayomiMediaDetails`, etc.)
  - `MangayomiRepoParser.kt` — Remote/offline repository index fetching and parsing
  - `MangayomiKitManager.kt` — Extension installation, disk discovery, caching, and preferences
  - `MangayomiSource.kt` — High-level `suspend` wrapper around `MangayomiJsRuntime`
  - `MangayomiJsRuntime.kt` — QuickJS engine setup, host bindings, and JS shims
- `src/test/kotlin/com/mangayomikit/MangayomiKitTest.kt` — Unit & live extension tests

## Module Breakdown

1. **Repository Layer (`MangayomiRepoParser`):** Fetches JSON indexes via OkHttp and deserializes JS entries into `MangayomiManifest`.
2. **Management Layer (`MangayomiKitManager`):** Persists `manifest.json` + `extension.js` per extension ID under `extensionsRoot` and caches `MangayomiSource` instances in a `ConcurrentHashMap`.
3. **Runtime Layer (`MangayomiJsRuntime`):** Evaluates `HOST_SHIM_JS` + `scriptContent` inside `quickJs(Dispatchers.IO)` and marshals JSON responses back to Kotlin using `kotlinx.serialization`.

## Runtime Architecture & Execution Lifecycle

Each `MangayomiSource` method call invokes `MangayomiJsRuntime.runProviderCall(expression)`:
1. Opens a QuickJS context on `Dispatchers.IO`.
2. Binds native Kotlin host functions (`__m_http`, `__m_doc_parse`, `__m_el_*`, `__m_pref_*`, `__m_crypto_*`, `__m_aes_crypt`, `__m_resolve`, `__m_reject`).
3. Injects `globalThis.__mangayomi_source` from `manifest`.
4. Evaluates `HOST_SHIM_JS` and the extension's `scriptContent`.
5. Instantiates `new DefaultExtension()`, seeds `globalThis.__mangayomi_pref_defaults` from `getSourcePreferences()`, awaits the target method, and returns the serialized JSON string to Kotlin.

## Kotlin-JavaScript Communication

- **Kotlin → JS:** Arguments are safely quoted/serialized (`JSONObject.quote(...)` or `json.encodeToString(manifest)`) and evaluated inside an `async` IIFE.
- **JS → Kotlin:** Async promises call `__m_resolve(result)` or `__m_reject(error)` which complete a Kotlin `CompletableDeferred<String>`.
- **DOM Nodes:** Parsed Jsoup `Element` instances are stored in a per-call `HashMap<Int, Element>` and referenced in JS by integer node IDs (`_id`).
