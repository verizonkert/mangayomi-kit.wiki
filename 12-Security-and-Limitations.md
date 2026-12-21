# 12. Security & Limitations

---

## Runtime Isolation

- Every extension call executes in a fresh, isolated **QuickJS** (`quickjs-kt`) instance created per call inside `MangayomiJsRuntime`.
- Extension state cannot leak across calls or across different extensions.
- Extensions have **no direct filesystem, reflection, or arbitrary JVM access**; they can only invoke the host bindings explicitly registered in `MangayomiJsRuntime` (`Client`, `Document`/`Element`, `SharedPreferences`, `CryptoJS`, `Base64`, etc.).

---

## Extension Trust

- Extensions are third-party scraper scripts fetched from remote repositories.
- Host apps should treat extension output (titles, URLs, HTML novel content, image/video URLs) as **untrusted external data** and sanitize or validate URLs before rendering or downloading.

---

## Network Security

- All HTTP requests from JS/Dart extensions flow through the host's `OkHttpClient` (`MangayomiJsRuntime.defaultHttpClient` or a custom client passed to `MangayomiKitManager`).
- Default client configuration prefers IPv4 DNS and applies a `callTimeout` to avoid indefinite stalls.
- Extensions that target sites protected by Cloudflare or strict anti-bot checks may return `HTTP 403` / `503` unless the host app supplies an `OkHttpClient` with a `CookieJar` and WebView-backed clearance cookies.

---

## File Access

- `MangayomiKitManager` stores each installed extension in its own directory under `extensionsRoot` (`manifest.json` + script file) and stores per-extension preferences separately.
- Installed scripts are never given direct access to `extensionsRoot` or arbitrary local files.

---

## Resource Management

- Each QuickJS runtime is closed immediately in a `finally` block after the `suspend` call completes.
- `MangayomiKitManager` caches loaded `MangayomiSource` instances and extension preferences in memory while keeping per-call JS execution stateless.

---

## Known Limitations

- **Best-Effort Dart Support (`sourceCodeLanguage == 0`):** `DartToJsConverter` handles common `dart_eval` patterns (e.g., `madara.dart`, `mangareader.dart`, `mmrcms.dart`, `nepnep.dart`, `mangahere.dart`, `mangapark.dart`), but complex Dart-only syntax (nested collection-`if`/`for`, multi-line raw regex edge cases, or external video extractors like `streamWishExtractor`) may fail compared to native JS (`sourceCodeLanguage == 1`).
- **No Built-in Headless Browser / WebView:** Extensions requiring interactive JavaScript challenges or Cloudflare Turnstile need a host-supplied `OkHttpClient` with clearance cookies.
- **No Native Dart VM:** `dart_eval` bytecode is not executed; `.dart` scripts are transpiled to JS at runtime.
