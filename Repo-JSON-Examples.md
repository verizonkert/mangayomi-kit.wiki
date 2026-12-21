Mangayomi extension repositories publish separate JSON index files for **Anime**, **Manga**, and **Light Novels**.

---

## 1. Anime Repository (`anime_index.json`)

Example repo URL:
```text
https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/main/anime_index.json
```

Example JSON (`itemType: 1`, `isManga: false`):
```json
[
  {
    "name": "AniKoto",
    "id": 1356478902,
    "baseUrl": "https://anikototv.to",
    "lang": "en",
    "typeSource": "single",
    "iconUrl": "https://www.google.com/s2/favicons?sz=256&domain=https://anikototv.to",
    "dateFormat": "",
    "dateFormatLocale": "",
    "isNsfw": false,
    "hasCloudflare": false,
    "sourceCodeUrl": "https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/refs/heads/main/javascript/anime/src/en/anikoto.js",
    "apiUrl": "",
    "version": "0.4.30",
    "isManga": false,
    "itemType": 1,
    "isFullData": false,
    "appMinVerReq": "0.5.0",
    "additionalParams": "",
    "sourceCodeLanguage": 1,
    "notes": ""
  },
  {
    "name": "ReAnime",
    "id": 631942785,
    "baseUrl": "https://reanime.cz",
    "lang": "en",
    "typeSource": "single",
    "iconUrl": "https://www.google.com/s2/favicons?sz=256&domain=https://reanime.cz",
    "dateFormat": "",
    "dateFormatLocale": "",
    "isNsfw": false,
    "hasCloudflare": false,
    "sourceCodeUrl": "https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/refs/heads/main/javascript/anime/src/en/reanime.js",
    "apiUrl": "https://reanime.cz",
    "version": "0.5.10",
    "isManga": false,
    "itemType": 1,
    "isFullData": false,
    "appMinVerReq": "0.5.0",
    "additionalParams": "",
    "sourceCodeLanguage": 1,
    "notes": ""
  }
]
```

---

## 2. Manga Repository (`index.json`)

Example repo URL:
```text
https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/main/index.json
```

Example JSON (`itemType: 0`, `isManga: true`):
```json
[
  {
    "name": "WeLoMa",
    "id": 1890238687,
    "baseUrl": "https://weloma.art",
    "lang": "ja",
    "typeSource": "single",
    "iconUrl": "https://raw.github.com/Swakshan/mangayomi-swak-extensions/main/javascript/icon/ja.weloma.jpg",
    "dateFormat": "",
    "dateFormatLocale": "",
    "isNsfw": false,
    "hasCloudflare": false,
    "sourceCodeUrl": "https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/refs/heads/main/javascript/manga/src/ja/weloma.js",
    "apiUrl": "",
    "version": "1.0.2",
    "isManga": true,
    "itemType": 0,
    "isFullData": false,
    "appMinVerReq": "0.5.0",
    "additionalParams": "",
    "sourceCodeLanguage": 1,
    "notes": ""
  },
  {
    "name": "Weeb Central",
    "id": 693275080,
    "baseUrl": "https://weebcentral.com",
    "lang": "en",
    "typeSource": "single",
    "iconUrl": "https://www.google.com/s2/favicons?sz=128&domain=https://weebcentral.com",
    "dateFormat": "",
    "dateFormatLocale": "",
    "isNsfw": false,
    "hasCloudflare": true,
    "sourceCodeUrl": "https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/refs/heads/main/javascript/manga/src/en/weebcentral.js",
    "apiUrl": "",
    "version": "0.1.3",
    "isManga": true,
    "itemType": 0,
    "isFullData": false,
    "appMinVerReq": "0.5.0",
    "additionalParams": "",
    "sourceCodeLanguage": 1,
    "notes": ""
  }
]
```

---

## 3. Novel Repository (`novel_index.json`)

Example repo URL:
```text
https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/main/novel_index.json
```

Example JSON (`itemType: 2`, `isManga: false`):
```json
[
  {
    "name": "Novelbuddy",
    "id": 2507947282,
    "baseUrl": "https://novelbuddy.me",
    "lang": "en",
    "typeSource": "single",
    "iconUrl": "https://www.google.com/s2/favicons?sz=256&domain=https://novelbuddy.me/",
    "dateFormat": "",
    "dateFormatLocale": "",
    "isNsfw": false,
    "hasCloudflare": false,
    "sourceCodeUrl": "https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/refs/heads/main/javascript/novel/src/en/novelbuddy.js",
    "apiUrl": "https://api.novelbuddy.me",
    "version": "0.2.2",
    "isManga": false,
    "itemType": 2,
    "isFullData": false,
    "appMinVerReq": "0.5.0",
    "additionalParams": "",
    "sourceCodeLanguage": 1,
    "notes": ""
  },
  {
    "name": "bookReadFree",
    "id": 2088776723,
    "baseUrl": "https://bookreadfree.com",
    "lang": "en",
    "typeSource": "single",
    "iconUrl": "https://cdn.pixabay.com/photo/2016/09/16/09/20/books-1673578_1280.png",
    "dateFormat": "",
    "dateFormatLocale": "",
    "isNsfw": false,
    "hasCloudflare": false,
    "sourceCodeUrl": "https://raw.githubusercontent.com/Mallyd11/mangayomi-anime-extensions/refs/heads/main/javascript/novel/src/en/bookReadFree.js",
    "apiUrl": "",
    "version": "0.1.0",
    "isManga": false,
    "itemType": 2,
    "isFullData": false,
    "appMinVerReq": "0.5.0",
    "additionalParams": "",
    "sourceCodeLanguage": 1,
    "notes": ""
  }
]
```


---

## 4. Dart-Based Extension Examples (`sourceCodeLanguage: 0`)

Repositories such as `mangayomi-forked/mangayomi-extensions` publish Dart (`dart_eval`) extensions with `"sourceCodeLanguage": 0` and `"sourceCodeUrl"` pointing to a `.dart` file. `mangayomi-kit` transpiles these to JavaScript at runtime via `DartToJsConverter` (`includeDart = true` by default).

Example repo URLs (`mangayomi-forked`):
```text
https://raw.githubusercontent.com/mangayomi-forked/mangayomi-extensions/main/index.json
https://raw.githubusercontent.com/mangayomi-forked/mangayomi-extensions/main/anime_index.json
https://raw.githubusercontent.com/mangayomi-forked/mangayomi-extensions/main/novel_index.json
```

Example Dart entries (Manga `itemType: 0`, Anime `itemType: 1`, Novel `itemType: 2`):
```json
[
  {
    "name": "Anikiga",
    "id": 554316969,
    "baseUrl": "https://anikiga.com",
    "lang": "tr",
    "typeSource": "madara",
    "iconUrl": "https://raw.githubusercontent.com/mangayomi-forked/mangayomi-extensions/main/dart/manga/multisrc/madara/src/tr/anikiga/icon.png",
    "dateFormat": "d MMMMM yyyy",
    "dateFormatLocale": "tr",
    "isNsfw": false,
    "hasCloudflare": false,
    "sourceCodeUrl": "https://raw.githubusercontent.com/mangayomi-forked/mangayomi-extensions/main/dart/manga/multisrc/madara/madara.dart",
    "apiUrl": "",
    "version": "0.1.4",
    "isManga": true,
    "itemType": 0,
    "isFullData": false,
    "appMinVerReq": "0.5.0",
    "additionalParams": "",
    "sourceCodeLanguage": 0,
    "notes": ""
  },
  {
    "name": "Gogoanime",
    "id": 1061885186,
    "baseUrl": "https://anitaku.to",
    "lang": "en",
    "typeSource": "single",
    "iconUrl": "https://raw.githubusercontent.com/mangayomi-forked/mangayomi-extensions/main/dart/anime/src/en/gogoanime/icon.png",
    "dateFormat": "",
    "dateFormatLocale": "",
    "isNsfw": false,
    "hasCloudflare": false,
    "sourceCodeUrl": "https://raw.githubusercontent.com/mangayomi-forked/mangayomi-extensions/main/dart/anime/src/en/gogoanime/gogoanime.dart",
    "apiUrl": "",
    "version": "0.1.2",
    "isManga": false,
    "itemType": 1,
    "isFullData": false,
    "appMinVerReq": "0.5.0",
    "additionalParams": "",
    "sourceCodeLanguage": 0,
    "notes": ""
  },
  {
    "name": "RoyalRoad",
    "id": 1021112861,
    "baseUrl": "https://royalroad.com",
    "lang": "en",
    "typeSource": "single",
    "iconUrl": "https://raw.githubusercontent.com/mangayomi-forked/mangayomi-extensions/main/dart/novel/src/en/royalroad/icon.png",
    "dateFormat": "MMM dd yyyy",
    "dateFormatLocale": "en",
    "isNsfw": false,
    "hasCloudflare": false,
    "sourceCodeUrl": "https://raw.githubusercontent.com/mangayomi-forked/mangayomi-extensions/main/dart/novel/src/en/royalroad/royalroad.dart",
    "apiUrl": "https://royalroad.com",
    "version": "0.0.1",
    "isManga": false,
    "itemType": 2,
    "isFullData": false,
    "appMinVerReq": "0.5.0",
    "additionalParams": "",
    "sourceCodeLanguage": 0,
    "notes": ""
  }
]
```
