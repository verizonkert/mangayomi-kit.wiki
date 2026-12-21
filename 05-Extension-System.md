# 05. Extension System

## Extension Architecture

Every Mangayomi JavaScript extension is a self-contained `.js` file declaring metadata (`mangayomiSources`) and `class DefaultExtension extends MProvider`.

## `MProvider` Structure & `DefaultExtension`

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
  async getPageList(url) { return []; }       // Manga
  async getVideoList(url) { return []; }      // Anime
  async getHtmlContent(name, url) { return ""; } // Novel
}
```

## Extension Metadata (`MangayomiManifest`)

Each extension entry carries `id`, `name`, `baseUrl`, `lang`, `typeSource`, `iconUrl`, `isNsfw`, `hasCloudflare`, `sourceCodeUrl`, `apiUrl`, `version`, `isManga`, `itemType`, `appMinVerReq`, `sourceCodeLanguage`, `notes`, and `pkgPath`.

## Manga, Anime, and Novel Extensions

- **Manga (`itemType = 0`):** `getDetail(url)` returns chapters; `getPageList(chapterUrl)` returns `List<MangayomiPage>` (image URL + optional per-page `headers`).
- **Anime (`itemType = 1`):** `getDetail(url)` returns episodes; `getVideoList(episodeUrl)` returns `List<MangayomiVideo>` (stream URL, `quality`, `headers`, `subtitles`, `audios`).
- **Novel (`itemType = 2`):** `getDetail(url)` returns chapters; `getHtmlContent(chapterName, chapterUrl)` returns chapter HTML string.

## Extension Compatibility

- **Supported:** JavaScript extensions (`sourceCodeLanguage == 1`) targeting `appMinVerReq` `0.5.0`+.
- **Not Supported:** Dart extensions (`sourceCodeLanguage == 0`), Mihon `.apk` extensions, Aidoku `.aix` WASM extensions, and FMD2 `.lua` modules.
