# 03. JavaScript Runtime

## Why QuickJS (`quickjs-kt`)?

`mangayomi-kit` embeds QuickJS via `io.github.dokar3:quickjs-kt:1.1.0` rather than using an Android `WebView`, Nashorn, or GraalJS:
- **Cross-platform:** Works identically on Android (via JNI) and standard JVM 17+ (Windows, Linux, macOS).
- **Modern JavaScript:** Supports ES2020+ syntax (`class`, `async`/`await`, arrow functions, optional chaining `?.`, template literals) used by modern Mangayomi extensions.
- **Headless & Sandboxed:** Requires no UI thread or browser window, and extensions have zero access to `java.io.File`, Android `Context`, or arbitrary JVM classes unless explicitly bound in `MangayomiJsRuntime`.

## `MangayomiJsRuntime`

```kotlin
class MangayomiJsRuntime(
    private val manifest: MangayomiManifest,
    private val scriptContent: String,
    private val httpClient: OkHttpClient = defaultHttpClient,
    private val preferencesStore: MutableMap<String, String> = ConcurrentHashMap()
)
```

### Constructor Parameters
- `manifest`: Extension metadata (`id`, `name`, `baseUrl`, `sourceCodeLanguage`, etc.). Injected into JS as `globalThis.__mangayomi_source` and used to resolve relative URLs in `Client`.
- `scriptContent`: Raw `.js` (or `.dart` when `sourceCodeLanguage == 0`) source code.
- `httpClient`: `OkHttpClient` used for all `Client` requests. Defaults to `MangayomiJsRuntime.defaultHttpClient`.
- `preferencesStore`: Thread-safe map backing `SharedPreferences` reads and writes across calls.

## Execution Lifecycle (`runProviderCall`)

Every method on `MangayomiSource` delegates to `MangayomiJsRuntime.runProviderCall(expression)` on `Dispatchers.IO`:

1. **Lazy Dart Transpilation:** `executableJs` is computed lazily. If `manifest.sourceCodeLanguage == 0`, `DartToJsConverter.convert(scriptContent)` rewrites the Dart source into JS `class DefaultExtension extends MProvider`; otherwise `scriptContent` is used as-is.
2. **Fresh QuickJS Context:** Opens `quickJs(Dispatchers.IO) { ... }` and creates a `CompletableDeferred<String>`.
3. **Host API Binding:** Calls `bindHostApis(this, lastHttpFailure)` to register native Kotlin functions (`__m_http`, `__m_doc_parse`, `__m_el_*`, `__m_pref_*`, `__m_crypto_*`, `__m_aes_crypt`, `__m_log`, `__m_sleep`, `__m_base64_*`) plus `__m_resolve` and `__m_reject`.
4. **Script Evaluation:**
   - Sets `globalThis.__mangayomi_source = <manifestJson>;`
   - Evaluates `HOST_SHIM_JS` (all host classes, polyfills, and Dart compatibility shims)
   - Evaluates `executableJs` (the extension itself)
5. **Instance & Preference Defaults Setup:**
   - Instantiates `const __ext = new DefaultExtension();`
   - Ensures `__ext.source` is populated from `globalThis.__mangayomi_source` if missing or empty.
   - Calls `__ext.getSourcePreferences()` (wrapped in `try/catch`) to populate `globalThis.__mangayomi_pref_defaults` with default values for `listPreference`, `switchPreferenceCompat`, `editTextPreference`, and `checkBoxPreference`.
6. **Async Execution & Resolution:** Awaits `($expression)` and calls `__m_resolve(...)` or `__m_reject(...)`.

## Why Per-Call Context Isolation?

Instead of keeping one QuickJS instance alive forever, `mangayomi-kit` creates and closes a QuickJS context per `runProviderCall`:
- **Thread Safety:** Coroutines from UI, background sync, and preloaders can call methods concurrently without synchronizing on a single-threaded JS VM.
- **Memory Safety:** HTML scraping creates dozens or hundreds of Jsoup `Element` handles in `domNodes`. Closing the context at the end of each call immediately discards `domNodes`, preventing native or JVM memory leaks.
- **Clean State:** Extension globals cannot leak or corrupt subsequent calls, while `preferencesStore` and `httpClient` (cookies, connection pool) remain persistent in Kotlin.

## Error Handling & HTTP Failure Context

When an extension fails during scraping, the raw JS error is often uninformative (e.g., `TypeError: cannot read property 'items' of undefined` because an API returned an HTML error page instead of JSON).

To make debugging actionable:
- `executeHttp` records any HTTP status `>= 400` into `lastHttpFailure` (e.g. `"HTTP 403 from https://example.com/api/v1/manga"`).
- When `__m_reject` fires, if `lastHttpFailure` is non-empty and the JS error doesn't already mention `"HTTP "`, `MangayomiJsRuntime` prepends it:
  `HTTP 403 from https://example.com/api/v1/manga — TypeError: ...`
- JSON decoding failures in `decodeSearchPage`, `getDetail`, `getPageList`, and `getVideoList` log `[MangayomiJsRuntime] <method> decode failed: ...` and fall back to safe empty models rather than crashing the caller.

## Runtime Limitations

- **No Browser DOM:** `window`, `document.querySelector`, `fetch`, and `XMLHttpRequest` are not provided. Extensions must use Mangayomi's `Client` and `Document` APIs.
- **No Built-in Cloudflare Solver:** Sites protected by interactive JS challenges or Turnstile return HTTP 403/503 unless you inject a custom `OkHttpClient` with a `CookieJar` and matching `User-Agent` (see [[10. Integration & Research|10-Integration-and-Research]]).
- **Sleep Cap:** `__m_sleep` (if used) clamps delays to `0..30,000 ms` to avoid runaway hangs.
- **Per-Call Startup Cost:** Because each call initializes QuickJS, avoid calling `MangayomiSource` in tight loops of hundreds of sequential calls when a single extension method can batch the work.
