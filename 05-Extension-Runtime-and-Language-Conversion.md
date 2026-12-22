## Runtime Overview

`mangayomi-kit` executes Mangayomi extensions inside a headless, sandboxed **QuickJS** engine (`io.github.dokar3:quickjs-kt`). No Flutter runtime, Dart VM, or WebView is required.

---

## QuickJS Integration

Each extension call creates a fresh `QuickJs` instance, binds host APIs (`Client`, `Document`, `Element`, `SharedPreferences`, `CryptoJS`), evaluates the extension script, runs the requested async method, and closes the runtime in a `finally` block:
- **Per-call isolation:** Zero shared mutable state across calls or extensions.
- **No direct OS/FS access:** Extensions can only call explicitly registered host bindings.

---

## `MangayomiJsRuntime`

`MangayomiJsRuntime(manifest, scriptContent, httpClient, prefGetter, prefSetter)`:

| Parameter | Type | Purpose |
| :--- | :--- | :--- |
| `manifest` | `MangayomiManifest` | Injected as `globalThis.__mangayomi_source` and used for relative URL resolution |
| `scriptContent` | `String` | Raw `.js` or `.dart` source code |
| `httpClient` | `OkHttpClient` | HTTP client used by JS `Client` (defaults to IPv4-first `defaultHttpClient`) |
| `prefGetter` / `prefSetter` | Lambdas | Bridges JS `SharedPreferences` to host storage |

---

## JavaScript Extensions

Extensions with `sourceCodeLanguage == 1` are native JavaScript defining `class DefaultExtension extends MProvider` and are evaluated directly by QuickJS without conversion.

---

## Dart Extensions

Extensions with `sourceCodeLanguage == 0` are written in Dart for `dart_eval` (`.dart` files). When `manifest.sourceCodeLanguage == 0`, `MangayomiJsRuntime` lazily transpiles `scriptContent` into JavaScript at runtime before evaluation, while keeping the original `.dart` file intact on disk.

---

## `DartToJsConverter`

`DartToJsConverter.convert(dartSource: String): String` is a source-to-source transpiler that converts Mangayomi `dart_eval` provider scripts into QuickJS-executable `class DefaultExtension extends MProvider` JavaScript.

---

## Dart-to-JavaScript Conversion

Key transformations performed by `DartToJsConverter`:
1. Strips `import`/`export`/`part`/`library` directives, `@override`, Dart constructors, and top-level `main(MSource)` factories.
2. Renames `class <Name> extends MProvider` to `class DefaultExtension extends MProvider`.
3. Rewrites triple-quoted strings (`"""..."""`, `'''...'''`), raw strings (`r'...'`), and `${expr}` / `$ident` string interpolation into JS template literals/strings.
4. Strips return/parameter/variable types (up to 4-level generics like `Future<Map<String, Map<String, List<String>>>>`), converts `static` methods, block/arrow getters, `async {`, and top-level functions.
5. Converts `for (final x in list)` to `for (const x of list)`, `is`/`is!` type checks, `Set` literals `{ a, b }`, collection-`if`/`for`, `..` cascades, and named arguments (`({ key: val })`).
6. Injects `this.source`, `this.client`, `this.baseUrl`, and `this.<method>()` prefixes where needed.

---

## Supported Dart Syntax

| Dart Feature | JS Output / Shim |
| :--- | :--- |
| `MProvider` subclass & `getPopular`/`search`/`getDetail`/`getPageList`/`getVideoList` | `class DefaultExtension extends MProvider` |
| `r'...'`, `"""..."""`, `$x`, `${expr}` | Escaped JS strings & template literals |
| `for (final x in list)` & `.where()` / `.any()` | `for (const x of list)` & `.filter()` / `.some()` |
| `x..a = 1..b = 2;` cascades | `((__c) => { __c.a = 1; __c.b = 2; return __c; })(x);` |
| `is List`, `is Map<K, V>`, `is String`, `is int` | `Array.isArray(...)`, `typeof ...` checks |
| `parseHtml`, `xpath`, `jsonDecode`, `Uri.parse`, `getPreferenceValue`, `parseStatus`, `sortMapList` | Provided by `HOST_SHIM_JS` |

---

## Conversion Limitations

`DartToJsConverter` is **best-effort** (not a full Dart AST compiler):
- Complex nested multi-line collection-`if`/`for` expressions (e.g., multi-line `SelectFilter` inside `if (...)`) may fail to transpile.
- Raw regex literals containing unmatched quotes/backticks can trigger `SyntaxError: unexpected end of string`.
- External Dart-only video extractors (such as `streamWishExtractor` in some Anime Dart scripts) are not bundled unless added to `HOST_SHIM_JS`.

---

## Runtime Errors

When a JS or transpiled Dart call throws, `MangayomiJsRuntime` enriches the error:
- Tracks the last HTTP `4xx`/`5xx` response in `Client` (`lastHttpFailure`) and prepends `HTTP <code> from <url>` to the JS error message.
- Preserves the JS error message and stacktrace (e.g., `SyntaxError`, `ReferenceError`, `cannot read property '...' of null`) for diagnostics.
