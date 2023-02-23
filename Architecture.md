Camellia is a browser extension build with latest versions of [React](https://reactjs.org), [Redux](https://redux.js.org) and [TypeScript](https://www.typescriptlang.org).

## Supported runtimes

Runtimes provide unique low-level extension APIs for interacting with browser like [bookmarks](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/bookmarks) and [storage](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage) APIs. Currently, Camellia supports only 3 runtimes:

- [Chromium](https://developer.chrome.com/docs/extensions/reference/) is a runtime for [Google Chrome](https://chrome.com), [Microsoft Edge](https://www.microsoft.com/en-us/edge), [Opera](https://www.opera.com), [Yandex Browser](https://browser.yandex.com) and other Chromium-based browsers that support installing extensions from [Chrome Web Store](https://chrome.google.com/webstore). Only 104 version or newer is supported because [this version introduced Favicon API for Manifest v3](https://bugs.chromium.org/p/chromium/issues/detail?id=104102#c63).
- [WebExtensions](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API) is a runtime for [Mozilla Firefox](https://www.mozilla.org/en-US/firefox/new/), [Tor Browser](https://www.torproject.org/download/) and other Firefox-based browsers that support installing extensions from [Add-ons for Firefox](https://addons.mozilla.org/en-US/firefox/) store.
- Web runtime is a special one used for development purposes only. Just because you can't use browser extensions on other extension pages (which new tab in Camellia is), it allows us to run Camellia as website instead of loading it as a browser extension. It mocks most of extension APIs using standard web APIs. It's recommended to use Web runtime in development and gain benefits from using other extensions like [React Developer Tools](https://github.com/facebook/react/tree/main/packages/react-devtools-extensions) and [Redux RevTools](https://github.com/reduxjs/redux-devtools).

We do not focus on supporting very old browsers. We support browsers whose versions are 1 year old or newer. We may drop support of old browsers in the extension via limiting minimum version in `manifest.json` file. We do not accept bug reports from such old browsers.

Note: Safari support is planned for the future.

## Internal APIs

We use abstraction layers to hide implementation details of some low-level APIs such as [extension APIs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API) and [Web APIs](https://developer.mozilla.org/en-US/docs/Web/API).

For example, Storage API may have a lot of different implementations: [local storage](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage/local), [storage that syncs between installations](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage/sync), [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API), also first two examples have different implementations for different runtimes: Chromium and WebExtensions. But all these implementations have unified public interface (API) for storage that makes it easier to maintain the codebase and helps our APIs to be predictable and easy to understand. 

React application interacts with all these APIs via [hooks](https://reactjs.org/docs/hooks-intro.html).

In the future we will provide mocks for most of APIs for simplifying development process, testing and Storybook.

## CSS

For CSS we use vanilla CSS and [CSS Modules](https://github.com/css-modules/css-modules).

We do not pass arbitrary CSS properties via [`style`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/style) attribute. When we need to pass some variable from JavaScript (React) to CSS, we use [CSS custom properties (variables)](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties).

We use [dts-css-modules-loader](https://github.com/Megaputer/dts-css-modules-loader) to generate `.d.ts` files for our CSS modules to ensure we use class names that exist and there are no typos.

We also define these CSS properties globally for all HTML elements:

- [`all: unset`](https://developer.mozilla.org/en-US/docs/Web/CSS/all) instead of [Reset CSS](https://meyerweb.com/eric/tools/css/reset/) and [Normalize.css](https://necolas.github.io/normalize.css/) to make sure all elements behave like plain `<div>` elements.
- Because `all: unset` resets all elements to be inline elements, but it's rare case when we need inline elements in our layout, that's why we also add [`display: block`](https://developer.mozilla.org/en-US/docs/Web/CSS/display) to all elements.
- [`box-sizing: border-box`](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing) on all elements to prevent unexpected layout bugs.

## Icons

We use [Google's Material Icons](https://fonts.google.com/icons?icon.style=Filled&icon.set=Material+Icons). Package [@material-design-icons/svg](https://www.npmjs.com/package/@material-design-icons/svg) provides these icons as SVGs.

## Favicons

### Chromium platform

In Chromium browsers we use Favicon API (available in Manifest V3).

### Other platforms

Currently, there are no APIs in WebExtensions platform (Firefox) to access favicons stored in browser. That's why we use proxy server for favicons until browser vendors will release official API for accessing cached favicons. There are tasks in official bug trackers, we track them in issue [#39](https://github.com/camellia-app/camellia/issues/39). 

As temporary solution we use our own [Website Icons Proxy](https://github.com/camellia-app/website-icons-proxy). This is a [Cloudflare Worker](https://workers.cloudflare.com) - a cloud function that runs on top of Cloudflare network written in TypeScript. This is special proxy that allows Camellia to download and cache favicons in Cloudflare CDN, so it works blazing fast and does not expose anything about Camellia users to websites. We build URLs like `https://website-icons.camellia.app/favicon?domain=google.com` and this URL may be safely used in [`<img>` HTML element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img) or [`url()` CSS function](https://developer.mozilla.org/en-US/docs/Web/CSS/url).

Please note that Website Icons Proxy instance deployed by Camellia maintainers (located at `https://website-icons.camellia.app`) is designed to work only with Camellia, it does not have any SLAs, it does not promise backward compatibility and does not give your any guarantees at all, so you should not use it for your projects. It's open source project, you should deploy your own instance of Website Icons Proxy.

## Internationalization

Please read "[Languages](https://github.com/camellia-app/camellia/wiki/Languages)" page to get know what languages we support.

Our translation files are fully compatible with the format used by Chromium and WebExtensions platforms. It would be good to read an article ["Internationalization" on MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Internationalization) to understand how they work in WebExtensions.

## Performance Measurement

To provide better experience to our users we collect some performance metrics to understand how smooth Camellia works and to detect any performance degradations. We use [Sentry](https://sentry.io/) for that purpose.

Currently, we track performance of these things:

1. How long it takes to open Camellia and see what happens during the process,
2. How long React hook is running,
3. And also we measure some browser events, like clicking a folder bookmark to open popup. 

Resources:

- [Overview of Sentry Performance feature](https://docs.sentry.io/product/performance/)
- [Documentation for JavaScript SDK](https://docs.sentry.io/platforms/javascript/performance/)