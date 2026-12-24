# double-meh ://

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/double-meh.svg
[npm-url]: https://npmjs.org/package/double-meh
[node-ci-img]: https://github.com/uhop/double-meh/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/double-meh/actions/workflows/tests.yml

`double-meh` is a modern, **fetch-native**, ESM HTTP I/O library for **browsers and CLIs** — a thin,
DX-first layer over `fetch()`. Spend the effort on _setup_ (inspectors, services, encoders) so that
_use_ stays trivial:

```js
import io from 'double-meh';

const person = await io.get('https://api.example.com/people/42');
```

The name is the `://` symbol — Alex Sexton's "walrus", a.k.a. a "double meh".

## Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/double-meh)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fdouble-meh&type=wikis).

## Highlights

- **The method declares the return shape.** `io.get(url)` → parsed data; `io.full.get(url)` → the
  full [response envelope](envelope); `io.stream.get(url)` → a `ReadableStream`. Options tune
  _behavior_, never the return type.
- **One envelope contract** — returned by `io.full.*` and carried by a thrown `BadStatus`
  (`error.status`, `error.data`).
- **Composable services** — [cache](services-cache) and [track](services-track) (dedup + prefetch),
  both on by default for GETs and QUERYs, [retry](services-retry) (verb-aware), [mock](services-mock) — in a
  priority onion.
- **Web-native streaming** — `io.stream.get` for streamed responses and the `io.stream.put/post/patch`
  request/response [duplexes](Concepts%3A-streaming) that drop straight into a `stream-chain`
  pipeline; parsed [record iteration](records) (JSONL / `json-seq`) and a reconnecting
  [SSE client](sse) on top.
- **REST-correctness built in** — conditional writes, idempotency keys, `problem+json`, content
  negotiation, query builders.
- **Zero dependencies. ESM. Browser · Node · Bun · Deno.**

## Documentation

**Guides**

- [Getting started](Getting-started) — install and your first requests
- [Core API](Core-API) — verbs, the callable `io`, `io.full`, `io.stream`, the return model
- [Requests & options](Requests-and-options) — the full option reference
- [Heya-io parity](Heya-io-parity) — the feature map for migrating from `heya/io` / `heya/io-node`
- [Release notes](Release-notes) — the long-form release history

**Concepts**

- [Return model](Concepts%3A-return-model) — the method declares the shape, options tune behavior
- [The pipeline](Concepts%3A-the-pipeline) — prepare → inspectors → track → services → transport
- [Streaming](Concepts%3A-streaming) — `io.stream.get` and the write duplexes
- [Response envelope](envelope) — the one envelope contract, shared with `BadStatus`
- [Events](events) — progress in both directions
- [Code‐forward](Concepts%3A-code-forward) — work before the page loads, and the `__doubleMeh` protocol
- [Pluggable envelopes](Concepts%3A-pluggable-envelopes) — custom error payload shapes

**Services**

- [cache](services-cache) — TTL, 304 revalidation, pattern invalidation
- [track](services-track) — run-level GET dedup, prefetch, `adopt`
- [retry](services-retry) — verb-aware retries and polling
- [mock](services-mock) — intercept without a server
- [bundle](bundle) — transparent request bundling
- [activity](services-activity) — opt-in counts of requests in flight and unfinished writes

**Modules**

- [fetch transport](transports-fetch) — the default wire
- [keys & URLs](key) — canonical request identity
- [helpers](helpers) — `update`, `paginate`, `getByIds`, `job`
- [records](records) — JSONL / `json-seq` iteration
- [sse](sse) — the reconnecting SSE client
- [storage backends](storage) — memory, fs, sqlite, Cache API
- [compression encoders](encoders) — gzip/deflate, opt-in br/zstd
- [Service Worker integration](sw) — the page half of the SW contract

**Cookbook**

Practical recipes — start with [Basics](Cookbook%3A-basics), then
[requests & responses](Cookbook%3A-requests-and-responses),
[caching](Cookbook%3A-caching), [deduping & prefetch](Cookbook%3A-deduping-and-prefetch),
[retries](Cookbook%3A-retries), [mocking](Cookbook%3A-mocking),
[streaming pipelines](Cookbook%3A-streaming-pipelines),
[conditional writes](Cookbook%3A-conditional-writes), [multiple APIs](Cookbook%3A-multiple-apis),
[adapting endpoints](Cookbook%3A-adapting-endpoints),
[code-forward snippets](Cookbook%3A-code-forward-snippets),
[no-build browser pages](Cookbook%3A-no-build-browser-pages), and
[esbuild bundles](Cookbook%3A-esbuild-bundles).
