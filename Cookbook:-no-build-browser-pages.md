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

Measured on double-meh 1.4.0, every module counted as the browser fetches it, compression applied per file the way a static server serves it:

| What the page imports      | Modules | Raw     | gzip   | brotli | Levels |
| -------------------------- | ------- | ------- | ------ | ------ | ------ |
| `double-meh` (the default) | 19      | 124,943 | 42,583 | 36,838 | 3      |
| Verbs only                 | 5       | 46,044  | 15,020 | 13,076 | 2      |
| Verbs, cache and track     | 10      | 73,166  | 24,831 | 21,487 | 2      |

"Levels" is how deep the import graph nests. A browser cannot discover a module until the one importing it has arrived, so three levels means three sequential fetches after the page reaches the import. A fast network shortens each fetch without removing the sequence.

The default entry pulls one more module the first time a request is cached: the storage ladder picks a backend and imports it, which is `storage/indexed-db.js` in a browser.

## Import only what the page uses

The default export assembles cache, track, retry, mock, bundle, encoders, helpers, records, SSE, and code-forward, because that is what a single import should give you. The [activity](services-activity) counter and the [Service Worker integration](sw) are imports of their own. A page that only sends requests can assemble a smaller instance instead:

```js
import io from 'double-meh/io.js';
import {fetchTransport} from 'double-meh/transports/fetch.js';

io.registerTransport('fetch', fetchTransport);
io.defaultTransport = fetchTransport;

const user = await io.get('/api/users/1');
```

`io.js` on its own has no transport registered, so those two lines are the minimum: a request has no way to send itself until they run. That is five modules and 13,076 bytes over brotli, against 19 modules and 36,838 for the full entry.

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
<link rel="modulepreload" href="/vendor/double-meh/limits.js" />
<link rel="modulepreload" href="/vendor/double-meh/envelope.js" />
<link rel="modulepreload" href="/vendor/double-meh/transports/fetch.js" />
```

Listing a module's dependencies explicitly is what makes this reliable across engines, instead of assuming the browser walks the graph from the entry alone. To generate the list for whichever entry the page uses, walk the imports once at build time or by hand — the graph is small enough to read.

Preloading does more for a no-build page than any other change on this page. Measured below, it recovers most of the distance to a bundle, because it replaces serial discovery with one parallel batch.

Serve the folder with a long `Cache-Control` and precompressed `.br` and `.gz` files beside each module. The files change only with a version bump, so they are safe to cache immutably.

## When to bundle instead

The same source through a bundler, for comparison. esbuild built these; double-meh has no bundler of its own and takes no position on which one to use. For the settings, see [esbuild bundles](Cookbook%3A-esbuild-bundles):

| Form                 | Requests | Raw     | gzip   | brotli |
| -------------------- | -------- | ------- | ------ | ------ |
| Bundled              | 1        | 112,806 | 28,115 | 23,917 |
| Bundled and minified | 1        | 53,737  | 19,420 | 17,509 |

One request instead of 19, and less than half the brotli. Minification does most of the byte saving; the bundling itself saves little, because compression already exploits the repetition across files.

### What the protocol changes, and what it does not

HTTP/2 multiplexes, so the request count stops mattering much. What survives is the graph: the browser parses a module, finds its imports, asks for those, and repeats. That discovery is serial no matter how many requests share the connection.

Median page load in milliseconds, Chromium, five runs per cell, measured on 2026-09-20, with a fixed delay added to every response to stand in for round-trip latency:

| Page                         | 2 ms | 50 ms |
| ---------------------------- | ---- | ----- |
| Full entry, HTTP/1.1         | 65   | 306   |
| Full entry, HTTP/2           | 82   | 261   |
| Full entry + preload, HTTP/2 | 59   | 154   |
| Bundled and minified, HTTP/2 | 38   | 129   |

Three things fall out of that. HTTP/2 on its own recovers little — 306 to 261 at 50 ms, about 15%, because multiplexing addresses the request count rather than the three serial levels. Preloading recovers far more, 261 to 154, landing within 25 ms of the bundle: it turns the graph into one parallel batch, which is the cost the protocol could not touch. And at 2 ms the HTTP/2 rows are _slower_ than HTTP/1.1, because the TLS handshake outweighs multiplexing when there is no latency to multiplex away.

Firefox produces the same shape: 317 / 297 / 175 / 143 at 50 ms. Measured on loopback with the delay applied per response, so it models round-trip latency only; bandwidth, congestion, and connection setup on a real network are outside it. The ratios carry the finding, and the milliseconds are an artifact of this rig.

### Cache granularity across a site

One page's cold load is the wrong unit once a site has several pages. A bundle is one cache entry, so a visitor fetches all of it to use any of it, and one changed module invalidates the whole thing. Modules are one cache entry each, so a page fetches what it imports and a second page pays only its delta.

Three pages, each importing more than the last: A sends requests, B adds cache and track, C uses the default entry. Cold cost per page, brotli:

| Page                 | Modules as shipped | Modules minified per file | Bundle for that page | One shared bundle |
| -------------------- | ------------------ | ------------------------- | -------------------- | ----------------- |
| A: verbs only        | 13,076             | 7,872                     | 6,560                | 17,509            |
| B: verbs+cache+track | 21,487             | 12,306                    | 10,981               | 17,509            |
| C: the default entry | 36,838             | 22,140                    | 17,509               | 17,509            |

And across a visit to all three in order, with the cache warm between pages:

| Strategy                  | A      | B      | C      | Total  |
| ------------------------- | ------ | ------ | ------ | ------ |
| Modules as shipped        | 13,076 | 8,411  | 15,351 | 36,838 |
| Modules minified per file | 7,872  | 4,434  | 9,834  | 22,140 |
| One shared bundle         | 17,509 | 0      | 0      | 17,509 |
| A bundle per page         | 6,560  | 10,981 | 17,509 | 35,050 |

The shared bundle wins the full traversal and loses every page that uses a subset: a visitor who only ever opens A pays 17,509 for the 6,560 they need. Per-page bundles invert that, and the traversal total hides how badly. Each page is a separate artifact with no module in common, so every page is a cold cache: the second page reuses nothing from the first, however much code they share. The column only pays off for a visitor who returns to the same page, which is why few projects ship this. Modules sit between: each page pays its own imports, and every later page pays only its delta.

Invalidation follows the same split. Change one module and a module-served page refetches 4,384 bytes, for `services/cache.js`; the shared bundle refetches all 17,509, for every visitor, because its hash moved.

Minifying each file on its own is the middle path, and it needs no bundler: a minifier walks the files and the graph stays intact. It recovers 40% to 43% here, which puts A within 1,400 bytes of a bundle built for A while keeping per-module caching.

Where that saving comes from is worth knowing, because the headline number misleads. Minification advertises a large cut on raw bytes, and compression has usually taken that cut already — it thrives on repeated indentation and on identifiers that repeat. Measured pass by pass on this source, against brotli instead of raw:

| What is removed     | brotli saved             |
| ------------------- | ------------------------ |
| Comments            | 23% of the file          |
| Whitespace proper   | 9% of what then remains  |
| Identifier renaming | 13% of what then remains |
| Syntax rewriting    | 2% of what then remains  |

Whitespace and syntax rewriting nearly vanish once the bytes are compressed, which is the usual disappointment behind a file that minified to a third of its size and then compressed to about what it would have anyway. What survives compression is the part that was never repetitive: comments are prose, and prose is the one thing brotli cannot fold away.

That points at a smaller step than minification for a page serving source. Stripping comments alone takes 23% off the compressed bytes, needs no renaming and no reformatting, and leaves code that still reads in devtools.

The share is larger than it looks, and it does not take a comment-heavy codebase to get there. This source keeps comments to why-markers by policy, and they are 16% of its raw bytes but 23% of its compressed ones: prose retains about 41% through brotli where code retains 27%, so the prose share grows as the bytes are squeezed. Comments are written for the people editing a library, and a browser serving source downloads them on every cold visit.

### The order to apply these

Narrow the imports first: importing only what the page uses beats shipping one bundle of everything, at 13,076 bytes over brotli against 17,509. Then preload what remains, which closes most of the latency gap without any tooling. Those two cost nothing but attention.

Past that the question is what a visitor's session looks like. A site whose visitors traverse most of it is what a shared bundle is for, and the totals above say so. A site where any one page uses a slice, or one that ships often enough for invalidation to matter, is where per-module caching pays — and per-file minification takes most of the byte penalty off without giving up the granularity.

For a public application on a slow network, bundling is usually still the answer, and none of this argues against it. The case for serving modules is a page whose visitors use part of it, on a network where the round trips are cheap.

## See also

- [Getting started](Getting-started) — the ordinary install-and-import path.
- [esbuild bundles](Cookbook%3A-esbuild-bundles) — the same package through a bundler: settings, module lists, and sizes.
- [Service Worker integration](sw) — `double-meh/sw.js`, which a no-build page imports through the same prefix.
- [Caching](Cookbook%3A-caching) — what the cache service does once attached.
- [Storage backends](storage) — the ladder behind that extra on-demand module.
