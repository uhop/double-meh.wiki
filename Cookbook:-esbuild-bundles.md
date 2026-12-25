# Cookbook: esbuild bundles

double-meh ships ES modules and has no build of its own, so a bundler reads its source directly. This page shows the esbuild settings, what ends up in the bundle, and what it weighs. `tests/cli/test-esbuild.js` checks the settings and the module lists on every test run. The sizes were measured on double-meh 1.4.0 with esbuild 0.28.2, gzip at level 9 and brotli at its default quality.

## Install

```bash
npm i double-meh
npm i -D esbuild
```

## Import the package by name

Import the main entry, or any module by its path under `src`. The package's exports map resolves `double-meh/<path>` to `src/<path>` in esbuild as it does in Node, so you skip the vendored copy and the import map:

```js
import io from 'double-meh'; // the full instance
import {createIO} from 'double-meh/io.js'; // one module by its path
```

## Build for the browser

```js
import * as esbuild from 'esbuild';

await esbuild.build({
  entryPoints: ['src/app.js'],
  bundle: true,
  format: 'esm',
  platform: 'browser',
  minify: true,
  outfile: 'public/app.js'
});
```

The same build from the command line:

```bash
npx esbuild src/app.js --bundle --format=esm --platform=browser --minify --outfile=public/app.js
```

The bundle loads no other file at run time, and esbuild prints no warnings for it. The modules that need Node (`storage/fs.js`, `storage/sqlite.js`, `storage/cache-dir.js`, and `encoders/zlib.js`) are outside the browser's import graph. Importing one into a browser bundle fails the build with `Could not resolve "node:…"`, which says that import belongs on the server.

## Import only what the page uses

The default export assembles the services that most applications use, because one import has to be enough for them. A page that needs less imports the pieces, and the bundle keeps only those. This one sends requests over `fetch` with retries, and leaves out the cache, track, mock, and bundle services:

```js
import {createIO} from 'double-meh/io.js';
import {installRetry} from 'double-meh/services/retry.js';
import {fetchTransport} from 'double-meh/transports/fetch.js';

export const io = createIO();
io.registerTransport('fetch', fetchTransport);
io.defaultTransport = fetchTransport;
installRetry(io);
io.retry.attach();
```

Each entry bundled alone, in bytes:

| Entry                                 | Modules | Raw     | gzip   | brotli |
| ------------------------------------- | ------- | ------- | ------ | ------ |
| `import io from 'double-meh'`         | 22      | 112,806 | 28,115 | 23,917 |
| The same, minified                    | 22      | 53,737  | 19,420 | 17,509 |
| `io.js` + the fetch transport + retry | 6       | 42,690  | 11,163 | 9,914  |
| The same, minified                    | 6       | 21,188  | 8,076  | 7,356  |

Minifying cuts the raw bytes by about half and takes 26% to 31% off the compressed ones. For what each pass of minification saves, see [No-build browser pages](Cookbook%3A-no-build-browser-pages#cache-granularity-across-a-site).

## Split out the storage backends

The default cache picks its storage at run time (IndexedDB, then the Cache API, then `sessionStorage`, then memory) and loads each backend with a dynamic `import()`. A bundle without splitting carries all four. With `splitting: true`, which needs `format: 'esm'` and an `outdir`, the IndexedDB, Cache API, and `sessionStorage` backends become chunks that the page loads only when the cache reaches them. The memory backend stays with the entry, because the cache's memory tier uses it from the start:

```js
await esbuild.build({
  entryPoints: ['src/app.js'],
  bundle: true,
  format: 'esm',
  platform: 'browser',
  minify: true,
  splitting: true,
  outdir: 'public/js'
});
```

For the full entry, minified, the page loads 50,421 bytes up front instead of 53,737, in three requests: the 47,025-byte entry chunk and two chunks it shares with the backends (2,891 and 505 bytes). The backend a browser picks arrives as one more request, 684 bytes for IndexedDB. The saving is small: 3,316 bytes before compression, against two more requests up front.

## Check a build in your tests

`metafile: true` reports what went into each output, which is enough to keep a bundle honest in a test:

```js
const result = await esbuild.build({
  entryPoints: ['src/app.js'],
  bundle: true,
  format: 'esm',
  platform: 'browser',
  write: false,
  metafile: true
});
const [output] = Object.values(result.metafile.outputs);
console.assert(output.imports.length === 0, 'the bundle loads no other file at run time');
```

## See also

- [No-build browser pages](Cookbook%3A-no-build-browser-pages) — serving the source without a build, and when a bundle wins.
- [Getting started](Getting-started) — the install and the first request.
- [Storage backends](storage) — the ladder behind the dynamic imports.
- [Retry](services-retry) — the service the smaller entry attaches.
