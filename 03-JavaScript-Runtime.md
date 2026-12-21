# 03. JavaScript Runtime

## QuickJS Integration

`mangayomi-kit` embeds QuickJS via `io.github.dokar3:quickjs-kt:1.1.0`, which runs on both **Android** (JNI native binaries) and **JVM** desktop platforms without needing Node.js or a WebView.

## `MangayomiJsRuntime`

Constructor:
```kotlin
class MangayomiJsRuntime(
    private val manifest: MangayomiManifest,
    private val scriptContent: String,
    private val httpClient: OkHttpClient = defaultHttpClient,
    private val preferencesStore: MutableMap<String, String> = ConcurrentHashMap()
)
```

## Runtime Initialization & JavaScript Execution

Every call runs inside `runProviderCall(expression)` on `Dispatchers.IO`:
- Creates a fresh `quickJs(Dispatchers.IO)` block so calls are isolated and thread-safe.
- Evaluates `globalThis.__mangayomi_source = <manifestJson>;`
- Evaluates `HOST_SHIM_JS` (host classes & polyfills).
- Evaluates the extension's `scriptContent` (defining `DefaultExtension`).
- Instantiates `const __ext = new DefaultExtension()`, awaits `($expression)`, and resolves via `CompletableDeferred<String>`.

## Context Management

- **Per-call isolation:** Each `runProviderCall` creates and closes its own QuickJS context and Jsoup `domNodes` map, preventing memory leaks from retained DOM trees.
- **Persistent state across calls:** `preferencesStore` (`ConcurrentHashMap<String, String>`) and `httpClient` (e.g., `CookieJar`) live on the Kotlin side and persist across calls.

## Error Handling

- JS exceptions are caught in the `try { ... } catch (e) { __m_reject(...) }` block and rethrown as `RuntimeException` with the JS message and stacktrace.
- If an HTTP call inside `executeHttp` returned status `>= 400`, `lastHttpFailure` records `"HTTP <code> from <url>"` and prepends it to any subsequent JS crash (e.g. `HTTP 403 from https://comix.to/api/v1/manga — cannot read property 'items' of undefined`).

## Runtime Limitations

- No browser DOM (`window`, `document.querySelector`, `fetch`, `XMLHttpRequest` are not standard browser globals unless shimmed; extensions must use Mangayomi's `Client` and `Document`).
- No built-in headless browser / WebView for solving JavaScript Cloudflare challenges.
- Each call spins up a QuickJS context, so bulk loops of hundreds of sequential calls inside Kotlin will instantiate QuickJS once per call.
