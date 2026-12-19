# mangayomi-kit Developer Wiki

`mangayomi-kit` lets any **Kotlin/JVM** or **Android** app load and run Mangayomi-compatible JavaScript extensions (`DefaultExtension extends MProvider`) inside a sandboxed QuickJS runtime.

## How It Works (Developer Flow)

1. **Fetch a repository index** (`MangayomiRepoParser.fetchExtensionsOrThrow`) to list available extensions.
2. **Install & cache** an extension on disk (`MangayomiKitManager.installFromRemote`).
3. **Load a `MangayomiSource`** (`manager.getOrLoadSource(installed)`).
4. **Query the source** (`getPopular`, `getLatestUpdates`, `search`, `getDetail`) and **render media** (`getPageList`, `getHtmlContent`, `getVideoList`).

## Wiki Structure

### Getting Started
- [[Installation]] — Add `mangayomi-kit` via Gradle (`mavenLocal` or GitHub `mvn-repo`) and configure Android permissions.
- [[Quick Start|Quick-Start]] — Minimal working example from repo URL to chapters and pages.

### Developer Guides
- [[Browse & Search|Browse-and-Search]] — Pagination, search queries, filters, and loading anti-hotlink cover images.
- [[Details & Reader|Details-and-Reader]] — Fetching metadata/chapters and building Manga, Novel, and Anime viewers (with Coil/Jetpack Compose examples).
- [[Extension Preferences|Extension-Preferences]] — Reading `getSourcePreferencesJson()` and saving settings via `setPreference()`.
- [[Custom OkHttp & Cloudflare|Custom-OkHttp-and-Cloudflare]] — Sharing cookies, custom headers, and Cloudflare WebView solvers.

### Reference & Debugging
- [[API Reference|API-Reference]] — Complete class, method, and model signatures.
- [[JS Runtime & Shims|JS-Runtime-and-Shims]] — Host globals exposed to JS extensions (`MProvider`, `Client`, `Document`, `SharedPreferences`, `CryptoJS`).
- [[Troubleshooting]] — Resolving common extension, Cloudflare, and network issues.
