# Troubleshooting

## Common Errors

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `HTTP 403` or `HTTP 503` | Target site is protected by Cloudflare or anti-bot rules | Supply a custom `OkHttpClient` with a `CookieJar` + matching `User-Agent` |
| `cannot read property '...' of null` / `undefined` | Upstream site changed its HTML layout or returned a blocked page | Upstream extension script needs updating |
| `Failed to download extension script from .../javascript/` | Repo `index.json` has a folder URL instead of a `.js` file URL | Use a repo with valid `.js` `sourceCodeUrl` entries |
| Extension missing from `parseIndex` | `includeDart = false` was passed for a `sourceCodeLanguage == 0` (Dart) extension | Omit `includeDart` or pass `includeDart = true` (default) to include Dart extensions via `DartToJsConverter` |
| Dart extension `SyntaxError` / missing helper | Complex `dart_eval` syntax not yet handled by `DartToJsConverter` | Prefer native JS (`sourceCodeLanguage == 1`) if available, or report the failing Dart pattern |
| `index.json: timeout` on Android Emulator | Emulator QEMU network/firewall or IPv6 DNS stall | Allow `qemu-system-x86_64.exe` in Windows Firewall or test on a physical device |
| Covers missing after the first few items | Site lazy-loads thumbnails in HTML (`style="background-image:..."` only on top items) | Upstream extension issue; `getDetail()` still loads the cover on the detail screen |
