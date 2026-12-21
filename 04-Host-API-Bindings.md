# 04. Host API Bindings

`MangayomiJsRuntime` exposes Mangayomi's expected JavaScript globals inside `HOST_SHIM_JS`, backed by Kotlin implementations in `bindHostApis`. This page explains **what** each binding provides and **why** specific behaviors are implemented.

---

## `MProvider`
Base class extended by every `DefaultExtension`:
- **Constructor:** Automatically sets `this.source` from `globalThis.__mangayomi_source` (the serialized `MangayomiManifest`).
- **Default Methods:** Provides safe no-op defaults for `supportsLatest` (`true`), `getHeaders(url)` (`{}`), `getPopular(page)`, `getLatestUpdates(page)`, `search(query, page, filters)`, `getDetail(url)`, `getPageList(url)`, `getVideoList(url)`, `getHtmlContent(name, url)`, `getFilterList()`, and `getSourcePreferences()`.
- **Why:** Extensions only need to override the methods relevant to their media type (e.g., Manga extensions don't need to implement `getVideoList` or `getHtmlContent`).

---

## `Client` (HTTP Networking)
`new Client(source)` wraps Kotlin's `OkHttpClient` via the async `__m_http` bridge:
- `await client.get(url, headers)`
- `await client.post(url, headers, body)`
- `await client.put(url, headers, body)`
- `await client.delete(url, headers, body)`
- `await client.head(url, headers)`

Returns `{ statusCode, body, headers }` (and `{ statusCode: 0, body: "", headers: {}, error: "..." }` on network exceptions).

### Key Behaviors & Why They Exist
1. **Automatic Relative URL Resolution:** If `url` starts with `/` (e.g. `/api/manga`) or doesn't have `http://`/`https://`, `executeHttp` resolves it against `manifest.baseUrl`. Protocol-relative URLs (`//cdn...`) are resolved to `https://cdn...`. Many extensions pass relative paths assuming the host resolves them.
2. **Default Desktop User-Agent:** If the extension does not pass a `User-Agent` header, `executeHttp` injects a modern Chrome desktop `User-Agent` (`Chrome/135.0.0.0`) so sites don't immediately reject requests with empty or `okhttp/4.x` user-agents.
3. **Case-Insensitive Response Headers:** Response headers are stored in both original case and lowercase (`respHeaders.put(name.lowercase(), value)`) because JS extensions frequently access `res.headers['set-cookie']` or `res.headers['Set-Cookie']`.
4. **Default `Content-Type`:** Non-GET/HEAD requests default to `application/x-www-form-urlencoded; charset=utf-8` unless a `Content-Type` header is explicitly provided.
5. **IPv4-First DNS (`defaultHttpClient`):** `Dns.SYSTEM.lookup(hostname)` is sorted with `Inet4Address` before IPv6 addresses to avoid multi-second IPv6 connection stalls on Android emulators and misconfigured dual-stack networks.

---

## `Document` & `Element` (HTML / XML Parsing)
`new Document(html)` extends `Element` and is backed by **Jsoup** (`org.jsoup.Jsoup`).

### Selectors & Attributes
- `select(css)` → `Element[]` (Jsoup CSS selector)
- `selectFirst(css)` → `Element | null`
- `xpath(expr)` → `Element[]` (Jsoup `selectXpath`)
- `xpathFirst(expr)` → `Element | null`
- `attr(name)` → `string`
- `hasAttr(name)` → `boolean`
- `getHref` (getter) → `this.attr('href')`
- `getSrc` (getter) → `this.attr('src')`

### Properties & Traversal
- **Properties:** `text`, `ownText`, `innerHtml`, `outerHtml`, `className`, `id`, `tagName`
- **Traversal:** `children` (`Element[]`), `parent` (`Element | null`), `nextElementSibling` (`Element | null`), `previousElementSibling` (`Element | null`)

> **Why integer node IDs?** Each `Element` is stored in a per-call `HashMap<Int, Element>` in Kotlin, and JS holds only `_id`. This avoids serializing HTML trees across the JNI boundary and ensures all DOM nodes are freed when the call ends.

---

## `SharedPreferences`
`new SharedPreferences()` bridges to Kotlin's `preferencesStore` (`ConcurrentHashMap<String, String>`):
- `get(key)`:
  1. Checks `preferencesStore[key]`.
  2. If missing/`null`, falls back to `globalThis.__mangayomi_pref_defaults[key]` (automatically seeded from `__ext.getSourcePreferences()` at the start of the call).
  3. Coerces `"true"` / `"false"` strings to JS booleans and integer strings (`/^-?\d+$/`) to JS `Number`s.
- `set(key, value)` / `put(key, value)`: Updates `preferencesStore` (or removes the key if `null`/`undefined`).

> **Why seed defaults and coerce types?** Extensions often call `new SharedPreferences().get("domain_idx")` expecting a number or boolean default from `getSourcePreferences()` even if the user has never opened settings.

---

## `CryptoJS` & Encoding
Backed by Java's `MessageDigest`, `Mac`, and `Cipher` (`AES/CBC/PKCS5Padding`):
- **Hashes:** `CryptoJS.MD5(msg)`, `CryptoJS.SHA256(msg)` (returns lowercase hex)
- **HMAC:** `CryptoJS.HmacSHA256(msg, key)`, `CryptoJS.HmacSHA1(msg, key)` (returns lowercase hex)
- **AES:** `CryptoJS.AES.encrypt(data, key, cfg)` and `CryptoJS.AES.decrypt(data, key, cfg)` (Base64 ciphertext, zero-padded/truncated key to 16/24/32 bytes, optional `cfg.iv` or 16-byte zero IV)
- **Encoders & Constants:** `CryptoJS.enc.Utf8`, `CryptoJS.enc.Base64`, `CryptoJS.enc.Hex` (`.parse` / `.stringify`), `CryptoJS.mode.CBC` / `ECB`, `CryptoJS.pad.Pkcs7`
- **Base64:** `btoa(str)` / `atob(str)` (plus `base64Encode` / `base64Decode` aliases)

---

## String, Unpacker & Logging Helpers
- `String.prototype`: `substringAfter`, `substringAfterLast`, `substringBefore`, `substringBeforeLast`, `substringBetween`, `contains`, `replaceAll` (plus standalone function variants `substringAfter(str, pat)`, etc.).
- `unpackJs(packed)`: Unpacks Dean Edwards `eval(function(p,a,c,k,e,r)...)` obfuscated scripts commonly used by video hosts.
- `console.log` / `info` / `warn` / `error`: Forwards to Kotlin stdout as `[MangayomiJS][LEVEL] ...`.

---

## Filter Injection in `search()`
When `MangayomiSource.search(query, page, filtersJson)` is called with empty/default `filtersJson` (`"[]"` or blank), `MangayomiJsRuntime` automatically calls `__ext.getFilterList()` inside a `try/catch` and passes the resulting array to `__ext.search(query, page, filters)`.
- **Why?** Many Mangayomi extensions index directly into `filters[0].state` without null-checking `filters`, so passing an empty `[]` from Kotlin would crash them.

---

## Dart Compatibility Shims
To support Dart extensions transpiled by `DartToJsConverter`, `HOST_SHIM_JS` also provides:
- **Collections & Strings:** `Array.prototype.add`, `addAll`, `firstOrNull`, `lastOrNull`, `List.generate`, `List.from`, `StringBuffer`, `getMapValue(map, key)`
- **HTML/JSON/URI:** `parseHtml(html)`, `xpath(target, expr)`, `jsonDecode`, `jsonEncode`, `json.decode`, `json.encode`, `Uri.parse`, `Uri.encodeComponent`, `Uri.decodeComponent`
- **Preferences & Filters:** `getPreferenceValue(sourceId, key)`, `EditTextPreference`, `ListPreference`, `CheckBoxPreference`, `SwitchPreferenceCompat`, `TextFilter`, `GroupFilter`, `CheckBoxFilter`, `SelectFilter`, `SelectFilterOption`
- **Models:** `MStatus`, `MManga`, `MChapter`, `MPages`, `MVideo`, `MTrack`
