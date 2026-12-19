# Custom OkHttp & Cloudflare

`mangayomi-kit` does not include a WebView-based Cloudflare solver out of the box. To support Cloudflare-protected sources (`hasCloudflare: true`), custom DNS, or shared cookies, pass your own `OkHttpClient` to `MangayomiKitManager`:

```kotlin
import com.mangayomikit.MangayomiKitManager
import okhttp3.CookieJar
import okhttp3.OkHttpClient
import java.io.File
import java.util.concurrent.TimeUnit

val customClient = OkHttpClient.Builder()
    .cookieJar(myPersistentCookieJar) // e.g. populated from WebView Cloudflare bypass
    .addInterceptor { chain ->
        val req = chain.request().newBuilder()
            .header("User-Agent", myWebViewUserAgent)
            .build()
        chain.proceed(req)
    }
    .connectTimeout(15, TimeUnit.SECONDS)
    .readTimeout(25, TimeUnit.SECONDS)
    .build()

val manager = MangayomiKitManager(
    extensionsRoot = File("extensions/mangayomi"),
    httpClient = customClient
)
```

## Image Loading Headers

Many sources require `Referer` or `Cookie` headers when loading cover art or chapter pages. Always forward `source.getHeaders(source.baseUrl)` (and per-page `page.headers`) to your image loader (such as Coil or Glide).
