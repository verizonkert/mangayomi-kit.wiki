## Runtime Isolation (QuickJS Sandbox)

> [!IMPORTANT]
> **Extensions cannot access your device's filesystem, other apps, Android system APIs, or other extensions' data.**

Every extension call runs inside a **fresh, isolated QuickJS (`quickjs-kt`) instance** created per call in `MangayomiJsRuntime` and closed immediately in a `finally` block:

| Capability | Allowed? | Details |
| :--- | :---: | :--- |
| **Local Filesystem (`File`, SD card, app data)** | ❌ **No** | No file I/O APIs are exposed to QuickJS. |
| **Android / JVM APIs (`Context`, `Activity`, reflection)** | ❌ **No** | Extensions run in pure JS with zero JVM/Android reflection access. |
| **Other Extensions' Data or Preferences** | ❌ **No** | State is not shared across calls; `SharedPreferences` is scoped per `extensionId`. |
| **External HTTP Requests (`Client`)** | ⚠️ **Controlled** | Routed solely through the host app's `OkHttpClient` (`defaultHttpClient` or your custom client). |
| **HTML Parsing & Crypto (`Document`, `CryptoJS`)** | ✅ **Yes** | Executed via registered host bindings (`Jsoup`, `CryptoJS`, `Base64`). |

---

## Extension Trust & Untrusted Output

> [!WARNING]
> Treat all data returned by third-party extensions (titles, image/video URLs, and novel HTML from `getHtmlContent`) as **untrusted external input**.

Host apps should:
- **Validate URLs** before loading or downloading (allow only `http://` and `https://` schemes; reject `file://`, `content://`, or `javascript:`).
- **Sanitize HTML** returned by `getHtmlContent(...)` before rendering in a WebView or rich-text view.

---

## Network Security & Hardening

All HTTP requests from JS and transpiled Dart extensions flow through `OkHttpClient`:
- Default client configuration prefers IPv4 DNS and applies a `callTimeout` (`15s`) to prevent indefinite network stalls.
- Extensions targeting Cloudflare-protected sites may return `HTTP 403` / `503` unless the host app provides an `OkHttpClient` with a `CookieJar` and clearance cookies.

> [!TIP]
> **Restricting Local / LAN Access (SSRF Protection):** If your app runs untrusted third-party repositories, attach an OkHttp `Interceptor` to block requests to `localhost`, `127.0.0.1`, or private LAN IP ranges:
>
> ```kotlin
> val safeClient = OkHttpClient.Builder()
>     .addInterceptor { chain ->
>         val host = chain.request().url.host
>         require(host != "localhost" && host != "127.0.0.1") { "Blocked host: $host" }
>         chain.proceed(chain.request())
>     }
>     .build()
> val manager = MangayomiKitManager(extensionsDir, httpClient = safeClient)
> ```

---

## File Access

- `MangayomiKitManager` stores each installed extension in its own directory under `extensionsRoot` (`manifest.json` + script file) and stores per-extension preferences separately.
- Extension scripts never receive direct paths or handles to `extensionsRoot`.

---

## Resource Management

- Each QuickJS runtime is closed immediately after the `suspend` call completes.
- `MangayomiKitManager` caches loaded `MangayomiSource` instances and preferences in memory while keeping per-call JS execution stateless.
- **Timeouts:** Wrap extension calls in `withTimeout(...)` in your host app so a buggy or infinite-loop script cannot hang a coroutine:

```kotlin
val popular = withTimeout(15_000L) {
    source.getPopular(1)
}
```

---

## Known Limitations

- **Best-Effort Dart Support (`sourceCodeLanguage == 0`):** `DartToJsConverter` handles common `dart_eval` patterns (e.g., `madara.dart`, `mangareader.dart`, `mmrcms.dart`, `nepnep.dart`, `mangahere.dart`, `mangapark.dart`), but complex Dart-only syntax (nested collection-`if`/`for`, multi-line raw regex edge cases, or external video extractors like `streamWishExtractor`) may fail compared to native JS (`sourceCodeLanguage == 1`).
- **No Built-in Headless Browser / WebView:** Extensions requiring interactive JavaScript challenges or Cloudflare Turnstile need a host-supplied `OkHttpClient` with clearance cookies.
- **No Native Dart VM:** `dart_eval` bytecode is not executed; `.dart` scripts are transpiled to JS at runtime.
