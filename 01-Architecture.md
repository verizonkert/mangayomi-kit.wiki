# 01. Architecture

## System Architecture

`mangayomi-kit` is organized into four distinct layers so that repository discovery, disk management, typed Kotlin APIs, and JavaScript execution remain cleanly separated:

```text
+-----------------------------------------------------------------------+
| Host Application (Android App / JVM App / CLI / Test Harness)         |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
| 1. Discovery Layer   | 2. Management Layer    | 3. Source API Layer   |
| MangayomiRepoParser  | MangayomiKitManager    | MangayomiSource       |
| - Fetch JSON indexes | - Disk install/remove  | - Typed suspend APIs  |
| - Filter JS / Dart   | - Source & pref cache  | - Domain models       |
+----------------------+------------------------+-----------------------+
                                                |
                                                v
+-----------------------------------------------------------------------+
| 4. Runtime Layer: MangayomiJsRuntime (+ DartToJsConverter)            |
| - Per-call isolated QuickJS context on Dispatchers.IO                 |
| - HOST_SHIM_JS <-> Kotlin native bindings:                            |
|   * Client            -> OkHttpClient (IPv4-first DNS, URL resolve)   |
|   * Document/Element  -> Jsoup (CSS + XPath, integer node IDs)        |
|   * SharedPreferences -> ConcurrentHashMap + getSourcePreferences()   |
|   * CryptoJS          -> MessageDigest, Mac, Cipher (AES/CBC/PKCS5)   |
+-----------------------------------------------------------------------+
```

## Project Structure

- `build.gradle.kts` — Kotlin/JVM 17 library build, dependencies (`quickjs-kt`, `okhttp`, `jsoup`, `kotlinx-serialization`, `org.json`), and `maven-publish` configuration.
- `src/main/kotlin/com/mangayomikit/`:
  - `MangayomiModels.kt` — Serializable data classes (`MangayomiManifest`, `MangayomiSearchPage`, `MangayomiMediaDetails`, `MangayomiPage`, `MangayomiVideo`, etc.) and enums (`MangayomiItemType`, `MangayomiMediaStatus`).
  - `MangayomiRepoParser.kt` — Fetches and parses remote or offline JSON repository indexes into `MangayomiManifest` lists.
  - `MangayomiKitManager.kt` — Installs, lists, caches, configures preferences for, and uninstalls extensions under a caller-provided `extensionsRoot` directory.
  - `MangayomiSource.kt` — High-level `suspend` wrapper exposing extension capabilities to host apps.
  - `MangayomiJsRuntime.kt` — Core QuickJS execution engine, native Kotlin host bindings, HTTP/DNS handling, and `HOST_SHIM_JS`.
  - `DartToJsConverter.kt` — Best-effort source-to-source transpiler converting `dart_eval` extensions (`sourceCodeLanguage == 0`) into `class DefaultExtension extends MProvider`.
- `src/test/kotlin/com/mangayomikit/MangayomiKitTest.kt` — Unit tests for index parsing and runtime shims, plus live integration tests against community repositories.

## Why This Architecture?

### 1. Per-Call QuickJS Isolation
Every call on `MangayomiSource` (such as `getPopular`, `search`, `getDetail`) spins up a fresh `quickJs(Dispatchers.IO)` context in `MangayomiJsRuntime.runProviderCall(expression)`, executes the call, and tears down the context when done.
- **Why not a single long-lived QuickJS instance?** QuickJS contexts are single-threaded and not inherently thread-safe across concurrent coroutines. Furthermore, HTML scraping creates many Jsoup `Element` objects. Tearing down the context per call guarantees thread safety, prevents cross-call global variable pollution, and immediately frees the per-call `domNodes` map so memory stays bounded.
- **What persists across calls?** State that *should* persist—user/extension preferences (`ConcurrentHashMap<String, String>`) and HTTP cookies/connections (`OkHttpClient`)—lives on the Kotlin side and is injected into each call.

### 2. Integer Handles for DOM Nodes
When JS calls `new Document(html)` or `el.select('.card')`, Jsoup parses the HTML on the Kotlin side and stores each `Element` in a per-call `HashMap<Int, Element>` (`domNodes`), returning only an integer ID (`_id`) to QuickJS.
- **Why?** Serializing an entire HTML DOM tree across the Kotlin–JS boundary on every query would be slow and memory-intensive. Integer handles keep the heavy `Element` objects in JVM memory while letting JS traverse `.select()`, `.xpath()`, `.parent`, and `.children` with minimal overhead.

### 3. Kotlin-Side JSON Deserialization
JS provider methods return plain JS objects/arrays, which `runProviderCall` converts with `JSON.stringify(...)` and passes back to Kotlin via `__m_resolve`. Kotlin then decodes the JSON using `kotlinx.serialization.json.Json` with `ignoreUnknownKeys = true`, `isLenient = true`, and `coerceInputValues = true`.
- **Why?** Community extensions vary widely in what optional fields they omit or return as `null`. Lenient Kotlin deserialization prevents minor schema quirks in a third-party script from crashing the host app.

## Runtime Execution Lifecycle

Each `MangayomiSource` call follows this exact sequence:

1. **Optional Dart Transpilation:** If `manifest.sourceCodeLanguage == 0`, `executableJs` lazily transpiles `scriptContent` via `DartToJsConverter.convert(scriptContent)`.
2. **Context Creation:** `runProviderCall` creates a `CompletableDeferred<String>` and opens `quickJs(Dispatchers.IO)`.
3. **Host Binding Registration:** `bindHostApis` registers `__m_http`, `__m_sleep`, `__m_log`, `__m_base64_*`, `__m_pref_*`, `__m_crypto_*`, `__m_aes_crypt`, `__m_doc_parse`, `__m_el_*`, `__m_resolve`, and `__m_reject`.
4. **Environment & Shim Evaluation:**
   - Evaluates `globalThis.__mangayomi_source = <manifestJson>;`
   - Evaluates `HOST_SHIM_JS` (defining `MProvider`, `Client`, `Document`, `Element`, `SharedPreferences`, `CryptoJS`, `unpackJs`, `String.prototype` helpers, and Dart compatibility shims).
   - Evaluates `executableJs` (defining `DefaultExtension`).
5. **Preference Default Seeding & Invocation:**
   - Instantiates `const __ext = new DefaultExtension();` (ensuring `__ext.source` is populated even if the extension forgot `super()` or overwrote it).
   - Calls `__ext.getSourcePreferences()` (if defined) and populates `globalThis.__mangayomi_pref_defaults` so `SharedPreferences.get(key)` returns extension-defined defaults when the user hasn't overridden a setting.
   - Awaits the target expression, serializes the result to string, and resolves or rejects the `CompletableDeferred`.
