# 05. Extension System

## Extension Architecture

Every Mangayomi extension is a self-contained script file hosted in a repository (typically on GitHub). In JavaScript extensions (`sourceCodeLanguage == 1`), the file defines metadata (`mangayomiSources`) and exports `class DefaultExtension extends MProvider`:

```javascript
class DefaultExtension extends MProvider {
  constructor() {
    super();
    this.client = new Client();
  }

  get supportsLatest() { return true; }
  getHeaders(url) { return { "Referer": this.source.baseUrl }; }

  async getPopular(page) { return { list: [], hasNextPage: false }; }
  async getLatestUpdates(page) { return { list: [], hasNextPage: false }; }
  async search(query, page, filters) { return { list: [], hasNextPage: false }; }
  async getDetail(url) { return { name: "", link: url, chapters: [] }; }

  // Media-specific methods:
  async getPageList(url) { return []; }          // Manga (itemType = 0)
  async getVideoList(url) { return []; }         // Anime (itemType = 1)
  async getHtmlContent(name, url) { return ""; } // Novel (itemType = 2)
}
```

## Extension Metadata (`MangayomiManifest`)

Repository indexes and `manifest.json` files map to `MangayomiManifest`:
- **Identity:** `id: Long`, `name: String`, `version: String`, `lang: String`, `iconUrl: String?`
- **Networking & Flags:** `baseUrl: String`, `apiUrl: String`, `hasCloudflare: Boolean`, `isNsfw: Boolean`, `additionalParams: String`
- **Classification:** `itemType: Int` (`0` = Manga, `1` = Anime, `2` = Novel), `isManga: Boolean`, `typeSource: String`, `isFullData: Boolean`
- **Distribution:** `sourceCodeLanguage: Int` (`1` = JavaScript, `0` = Dart), `sourceCodeUrl: String`, `appMinVerReq: String`, `notes: String`, `pkgPath: String`

> **Why `this.source` matters:** Extensions rely on `this.source.baseUrl`, `this.source.lang`, and `this.source.id` at runtime. `MangayomiJsRuntime` injects the full `MangayomiManifest` JSON into `globalThis.__mangayomi_source` and ensures `__ext.source` is populated even if an extension omits `super()` or overrides `source` with an empty object.

## Manga, Anime, and Novel Flows

1. **Manga (`itemType = 0`):**
   - `getPopular`, `getLatestUpdates`, `search` → `MangayomiSearchPage` (`list` of `MangayomiMediaItem`)
   - `getDetail(item.link)` → `MangayomiMediaDetails` with `chapters` (`MangayomiChapter`)
   - `getPageList(chapter.url)` → `List<MangayomiPage>` (note: extensions may return either plain URL strings or `{ url, headers }` objects; `MangayomiJsRuntime` normalizes both)
2. **Anime (`itemType = 1`):**
   - `getDetail(item.link)` → `MangayomiMediaDetails` with episodes in `chapters`
   - `getVideoList(episode.url)` → `List<MangayomiVideo>` (containing stream `url`, `quality`, `originalUrl`, per-stream `headers`, `subtitles`, and `audios`)
3. **Light Novel (`itemType = 2`):**
   - `getDetail(item.link)` → `MangayomiMediaDetails` with chapters in `chapters`
   - `getHtmlContent(chapter.name, chapter.url)` → HTML `String` of the chapter body

## Dart Extension Support (`DartToJsConverter`)

Many Mangayomi repositories (such as `mangayomi-forked/mangayomi-extensions`) distribute `dart_eval` extensions (`sourceCodeLanguage == 0`) instead of JavaScript. Rather than embedding a Dart VM, `mangayomi-kit` includes `DartToJsConverter`:

- **What it does:** Performs a best-effort source-to-source conversion of Dart provider code into QuickJS-executable JavaScript:
  - Strips `import`/`export`/`part`/`library` directives and `@override` annotations
  - Renames `class <Name> extends MProvider` to `class DefaultExtension extends MProvider` and removes Dart constructors/`main(MSource)` factories
  - Converts Dart raw strings (`r'...'`), string interpolation (`$x`, `${expr}`), `for (final x in list)`, type annotations, `async {`, null-aware `?[`, non-null `!`, named arguments (`({ key: val })` or positional stripping), and `as Type` casts
  - Prefixes bare `source.`, `client.`, and class method calls with `this.`
- **Why best-effort:** Complex Dart-specific libraries or custom `dart:typed_data` / `dart:convert` edge cases not covered by `HOST_SHIM_JS` may still fail at runtime, so native JS (`sourceCodeLanguage == 1`) remains the most reliable format.

## Ecosystem Compatibility Summary

- **Supported:**
  - Mangayomi JavaScript extensions (`sourceCodeLanguage == 1`) — **First-class**
  - Mangayomi `dart_eval` extensions (`sourceCodeLanguage == 0`) — **Best-effort** via `DartToJsConverter`
- **Not Supported:**
  - Mihon / Tachiyomi `.apk` extensions (Android DEX bytecode)
  - Aidoku `.aix` extensions (WebAssembly — use `aidoku-kit`)
  - FMD2 `.lua` modules
