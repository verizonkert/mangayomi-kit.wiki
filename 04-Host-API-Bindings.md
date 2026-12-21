# 04. Host API Bindings

`MangayomiJsRuntime` exposes the following host classes and utilities in `HOST_SHIM_JS`.

## `MProvider`
Base class extended by `DefaultExtension`. Automatically sets `this.source` from `globalThis.__mangayomi_source` and provides default implementations for `supportsLatest`, `getHeaders`, `getPopular`, `getLatestUpdates`, `search`, `getDetail`, `getPageList`, `getVideoList`, `getHtmlContent`, `getFilterList`, and `getSourcePreferences`.

## `Client` API
HTTP client backed by `OkHttpClient` (`defaultHttpClient` uses IPv4-first DNS, 12s connect, 20s read, 25s call timeout):
- `await client.get(url, headers)`
- `await client.post(url, headers, body)`
- `await client.put(url, headers, body)`
- `await client.delete(url, headers, body)`
- `await client.head(url, headers)`

Returns `{ statusCode, body, headers }` (and `error` on network failure). Relative URLs (e.g. `/series/...` or `//cdn...`) are automatically resolved against `manifest.baseUrl`. A default desktop Chrome `User-Agent` is injected if none is provided.

## `Document` API & `Element` API
HTML parser backed by **Jsoup** (`new Document(html)` extends `Element`):
- **Selectors:** `select(css)`, `selectFirst(css)`, `xpath(expr)`, `xpathFirst(expr)`
- **Attributes:** `attr(name)`, `hasAttr(name)`, `getHref`, `getSrc`
- **Properties:** `text`, `ownText`, `innerHtml`, `outerHtml`, `className`, `id`, `tagName`
- **Traversal:** `children`, `parent`, `nextElementSibling`, `previousElementSibling`

## `SharedPreferences` API
`new SharedPreferences()`:
- `get(key)` — Reads from `preferencesStore`, falling back to `globalThis.__mangayomi_pref_defaults` (seeded from `getSourcePreferences()`). Automatically converts `"true"`/`"false"` to booleans and pure integer strings (e.g. `"1"`) to JS `Number`.
- `set(key, value)` / `put(key, value)` — Updates `preferencesStore`.

## `CryptoJS` API
Backed by Java `MessageDigest`, `Mac`, and `Cipher` (`AES/CBC/PKCS5Padding`):
- `CryptoJS.MD5(msg)`, `CryptoJS.SHA256(msg)`
- `CryptoJS.HmacSHA256(msg, key)`, `CryptoJS.HmacSHA1(msg, key)`
- `CryptoJS.AES.encrypt(data, key, cfg)` / `CryptoJS.AES.decrypt(data, key, cfg)`
- `CryptoJS.enc.Utf8`, `CryptoJS.enc.Base64`, `CryptoJS.enc.Hex`
- `CryptoJS.mode.CBC` / `ECB`, `CryptoJS.pad.Pkcs7`

## Base64 & JavaScript Helper Functions
- `btoa(str)` / `atob(str)` via `java.util.Base64`
- `unpackJs(packed)` — Unpacks Dean Edwards `p,a,c,k,e,r` obfuscated JS
- `console.log` / `info` / `warn` / `error`
- `String.prototype` helpers: `substringAfter`, `substringAfterLast`, `substringBefore`, `substringBeforeLast`, `substringBetween`

## Filter Injection
When `search(query, page)` is called with empty/default filters (`"[]"`), `MangayomiJsRuntime` runs `__ext.getFilterList()` inside a `try/catch` block (falling back to `[]` if an extension throws `"getFilterList not implemented"`).
