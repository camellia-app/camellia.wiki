Camellia supports multiple runtimes. Each runtime and even browser may have its own features and limitations.

* ✅ — supported
* ⚠️ — not supported but have a workaround
* ⛔️ — it's not possible to support a browser because of this

|Feature                | Chrome | Firefox | Opera | Safari |
|-----------------------|--------|---------|-------|--------|
| [`bookmarks` permission](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions) | ✅ | ✅ | ✅ | ⛔️ |
| `favicon` permission | ✅ | ⚠️ <sup>1</sup> | ⚠️ <sup>1</sup> | ⚠️ <sup>1</sup> |
| [`newtab` property in `chrome_url_overrides`](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/chrome_url_overrides) | ✅ | ✅ | ⛔️ | ✅ |
| [`storage.sync` API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage/sync) | ✅ | ✅ | ⚠️ <sup>2</sup> | ⚠️ <sup>2</sup> |

Notes:

1. [website-icons-proxy](https://github.com/camellia-app/website-icons-proxy) used to serve favicons. It's less accurate than the native API for favicons and requires an internet connection to fetch them. Favicons from websites that accessbile only from a private network (like local home network or portals hidden behind corporate VPN) won't be available.
2. `storage.local` used as a fallback. It leads to missing options sync between browsers.