# Cookbook: No-build browser pages

double-meh ships source: `.js` files with `.d.ts` sidecars, no build step, no bundle. A page that serves ES modules straight from disk can use it as-is, with nothing in between. This page covers what that takes, what it costs, and when to bundle instead.

The recipes below were run in Chromium, Firefox and Playwright's WebKit. Playwright's WebKit is not WebKitGTK, so it stands in for Safari without proving it.

## When to serve modules directly

Serving modules directly suits an internal tool, a local-network application, or an admin page — somewhere the round trips are cheap and a build pipeline costs more than it returns. A public page on a slow network wants a bundle; see [When to bundle instead](#when-to-bundle-instead) for the measured difference.

## Vendor the source

Install the package, then copy its `src` folder to wherever the page serves static files from:

```bash
npm i double-meh
cp -r node_modules/double-meh/src public/vendor/double-meh
```

The copy is the whole distribution. Nothing is generated, so vendoring is the install step.

## Map the package with one prefix

Add an import map before the first module script:

```html
<script type="importmap">
  {
    "imports": {
      "double-meh": "/vendor/double-meh/index.js",
      "double-meh/": "/vendor/double-meh/"
    }
  }
</script>
<script type="module" src="/app.js"></script>
```

Two entries cover the package. The bare specifier resolves the default entry, and the trailing-slash prefix resolves every subpath, so `app.js` writes the same imports a Node consumer writes:

```js
import io from 'double-meh';
import {installSW} from 'double-meh/sw.js';
```

One prefix is enough because the package's `exports` map is `{".": "./src/index.js", "./*": "./src/*"}`, and the wildcard does not rewrite what it matches. A map that transformed its match, such as `"./*": "./src/*.js"`, would make every subpath spell differently on each side and force you to list files by hand.

Modules inside the package import each other by relative path, including the storage backends it loads on demand, so the prefix covers those too without further entries.

## What it costs

Measured on double-meh 1.2.0, every module counted as the browser fetches it, compression applied per file the way a static server serves it:

| What the page imports     | Modules | Raw     | gzip   | brotli | Levels |
| ------------------------- | ------- | ------- | ------ | ------ | ------ |
| `double-meh` (everything) | 18      | 102,120 | 34,904 | 30,143 | 3      |
| Verbs only                | 4       | 35,318  | 11,236 | 9,753  | 2      |
| Verbs, cache and track    | 9       | 59,851  | 20,160 | 17,409 | 2      |

"Levels" is how deep the import graph nests. A browser cannot discover a module until the one importing it has arrived, so three levels means three sequential fetches after the page reaches the import. A fast network shortens each fetch without removing the sequence.

The default entry pulls one more module the first time a request is cached: the storage ladder picks a backend and imports it, which is `storage/indexed-db.js` in a browser.

## Import only what the page uses

The default export assembles every service — cache, track, retry, mock, bundle, encoders, helpers, records, SSE and code-forward — because that is what a single import should give you. A page that only sends requests can assemble a smaller instance instead:

```js
import io from 'double-meh/io.js';
import {fetchTransport} from 'double-meh/transports/fetch.js';

io.registerTransport('fetch', fetchTransport);
io.defaultTransport = fetchTransport;

const user = await io.get('/api/users/1');
```

`io.js` on its own has no transport registered, so those two lines are the minimum: without them a request has nothing to send itself with. That is four modules and 9,753 bytes over brotli, against 18 modules and 30,143 for the full entry.

Add services one at a time, each as an install call followed by its `attach`:

```js
import {installCache} from 'double-meh/services/cache.js';
import {installTrack} from 'double-meh/services/track.js';

installTrack(io);
io.track.attach();
installCache(io);
io.cache.attach();
```

Order matters here the way it does in the default entry: install track before cache, because cache shares the decoded envelope track holds.

## Flatten the waterfall with modulepreload

Preloading turns the sequential levels into one parallel batch. List the modules the page imports:

```html
<link rel="modulepreload" href="/vendor/double-meh/io.js" />
<link rel="modulepreload" href="/vendor/double-meh/key.js" />
<link rel="modulepreload" href="/vendor/double-meh/envelope.js" />
<link rel="modulepreload" href="/vendor/double-meh/transports/fetch.js" />
```

Listing a module's dependencies explicitly is what makes this reliable across engines, instead of assuming the browser walks the graph from the entry alone. To generate the list for whichever entry the page uses, walk the imports once at build time or by hand — the graph is small enough to read.

Serve the folder with a long `Cache-Control` and precompressed `.br` and `.gz` files beside each module. The files change only with a version bump, so they are safe to cache immutably.

## When to bundle instead

The same source through a bundler, for comparison. esbuild built these; double-meh has no bundler of its own and takes no position on which one to use:

| Form                 | Requests | Raw    | gzip   | brotli |
| -------------------- | -------- | ------ | ------ | ------ |
| Bundled              | 1        | 95,893 | 23,669 | 20,295 |
| Bundled and minified | 1        | 45,975 | 16,323 | 14,786 |

Bundling buys one request instead of 18 and cuts brotli by half. Minification does most of that work; the bundling itself saves little, because compression already exploits the repetition across files.

Importing only what the page uses beats bundling everything. Four modules of verbs cost 9,753 bytes over brotli, and the bundled, minified full entry costs 14,786. Narrow the imports first. Bundle when the number of requests is the problem.

## See also

- [Getting started](Getting-started) — the ordinary install-and-import path.
- [Service Worker integration](sw) — `double-meh/sw.js`, which a no-build page imports through the same prefix.
- [Caching](Cookbook%3A-caching) — what the cache service does once attached.
- [Storage backends](storage) — the ladder behind that extra on-demand module.
