# mangayomi-kit

A lightweight Kotlin/JVM and Android library for running **Mangayomi-compatible JavaScript extensions** (`DefaultExtension extends MProvider`) using **QuickJS**.

## Supported Content Types

| Type | `itemType` | Key Methods |
| :--- | :--- | :--- |
| **Manga** | `0` (`MangayomiItemType.MANGA`) | `getPopular`, `getLatestUpdates`, `search`, `getDetail`, `getPageList` |
| **Anime** | `1` (`MangayomiItemType.ANIME`) | `getPopular`, `getLatestUpdates`, `search`, `getDetail`, `getVideoList` |
| **Light Novels** | `2` (`MangayomiItemType.NOVEL`) | `getPopular`, `getLatestUpdates`, `search`, `getDetail`, `getHtmlContent` |

## Documentation Pages

- [[Installation]] — Gradle setup (`mavenLocal`, GitHub Maven, JitPack) and Android permissions
- [[Quick Start]] — End-to-end example for fetching, installing, browsing, and reading
- [[API Reference]] — Classes, methods, and data models
- [[JS Runtime & Shims]] — Built-in QuickJS globals (`MProvider`, `Client`, `Document`, `SharedPreferences`, `CryptoJS`)
- [[Custom OkHttp & Cloudflare]] — Passing your own `OkHttpClient`, `CookieJar`, or Cloudflare solver
- [[Troubleshooting]] — Diagnosing extension errors vs. kit errors
