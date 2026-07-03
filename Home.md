# double-meh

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
  both on by default for GETs, [retry](services-retry) (verb-aware), [mock](services-mock) — in a
  priority onion.
- **Web-native streaming** — `io.stream.get` for streamed responses and the `io.stream.put/post/patch`
  request/response [duplexes](Concepts%3A-streaming) that drop straight into a `stream-chain`
  pipeline; parsed [record iteration](records) (JSONL / `json-seq`) and a reconnecting
  [SSE client](sse) on top.
- **REST-correctness built in** — conditional writes, idempotency keys, `problem+json`, content
  negotiation, query builders.
- **Zero dependencies. ESM. Browser · Node · Bun · Deno.**

## Start here

- [Getting started](Getting-started) — install and your first requests.
- [Core API](Core-API) — verbs, the callable `io`, `io.full`, `io.stream`, the return model.
- [Requests & options](Requests-and-options) — the full option reference.
- [Streaming](Concepts%3A-streaming) — `stream`, `io.stream.get`, the write duplexes, plus
  [records](records) and [SSE](sse).
- **Cookbooks** — practical recipes; see the sidebar (start with [Basics](Cookbook%3A-basics)).

Migrating from `heya/io` / `heya/io-node`? The feature parity map lives in the repo at
`dev-docs/heya-io-parity.md`.
