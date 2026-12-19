# JS Runtime & Shims

`MangayomiJsRuntime` executes Mangayomi JS extensions inside a sandboxed **QuickJS** (`quickjs-kt`) instance and exposes the host APIs expected by `DefaultExtension extends MProvider`:

## Host Globals

- **`MProvider`**: Base class with `this.source` populated from `MangayomiManifest`.
- **`Client`**: HTTP client (`get`, `post`, `put`, `delete`, `head`) backed by `OkHttpClient`.
  - Automatically resolves relative URLs (e.g. `/series/...`) against `manifest.baseUrl`.
  - Injects a default desktop Chrome `User-Agent` when none is specified.
  - Captures HTTP `4xx`/`5xx` status context when an extension subsequently throws.
- **`Document` & `Element`**: HTML parser backed by **Jsoup**:
  - `select(css)`, `selectFirst(css)`, `xpath(expr)`, `xpathFirst(expr)`
  - `attr(name)`, `hasAttr(name)`, `text`, `ownText`, `innerHtml`, `outerHtml`, `className`, `id`, `tagName`, `getHref`, `getSrc`
  - `children`, `parent`, `nextElementSibling`, `previousElementSibling`
- **`SharedPreferences`**: Key-value store (`get`, `set`, `put`) automatically seeded with default values from `getSourcePreferences()` (including numeric & boolean conversion).
- **`CryptoJS`**: `AES` (CBC/PKCS5Padding), `MD5`, `SHA256`, `HmacSHA256`, `HmacSHA1`, and `enc.Utf8` / `enc.Base64` / `enc.Hex`.
- **Utilities**: `btoa`, `atob`, `unpackJs`, `console.log`/`info`/`warn`/`error`, and `String.prototype` helpers (`substringAfter`, `substringAfterLast`, `substringBefore`, `substringBeforeLast`, `substringBetween`).

## Filter Fallback

When `search(query, page)` is called without custom filters, `MangayomiJsRuntime` automatically calls `__ext.getFilterList()` inside a `try/catch` block and falls back to `[]` if an extension throws `"getFilterList not implemented"`.
