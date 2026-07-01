# double-meh

`double-meh` is a modern, **fetch-native**, ESM HTTP I/O library for **browsers and CLIs** — a thin,
DX-first layer over `fetch()`. Spend the effort on _setup_ (inspectors, services, encoders) so that
_use_ stays trivial:

```js
import io from 'double-meh';

const person = await io.get('https://api.example.com/people/42');
```

The name is the `://` symbol — Alex Sexton's "walrus", a.k.a. a "double meh".

## Highlights

- **The method declares the return shape.** `io.get(url)` → parsed data; `io.full.get(url)` → the
  full [[response envelope|Concepts:-Response-envelope]]; `io.stream.get(url)` → a `ReadableStream`. Options tune
  _behavior_, never the return type.
- **One envelope contract** — returned by `io.full.*` and carried by a thrown `BadStatus`
  (`error.status`, `error.data`).
- **Composable services** — [[cache|services-cache]], [[track|services-track]] (dedup + prefetch),
  [[retry|services-retry]] (verb-aware), [[mock|services-mock]] — in a priority onion.
- **Web-native streaming** — `io.stream` for streamed responses and the `ios` request/response
  [[duplex|Concepts:-Streaming]] that drops straight into a `stream-chain` pipeline.
- **REST-correctness built in** — conditional writes, idempotency keys, `problem+json`, content
  negotiation, query builders.
- **Zero dependencies. ESM. Browser · Node · Bun · Deno.**

## Start here

- [[Getting started|Getting-Started]] — install and your first requests.
- [[Core API|io]] — verbs, the callable `io`, `io.full`, `io.stream`, the return model.
- [[Requests & options|Requests-and-Options]] — the full option reference.
- [[Streaming|Concepts:-Streaming]] — `stream`, `io.stream`, and the `ios` duplex.
- **Cookbooks** — practical recipes; see the sidebar (start with [[Basics|Cookbook:-Basics]]).

Migrating from `heya/io` / `heya/io-node`? The feature parity map lives in the repo at
`dev-docs/heya-io-parity.md`.
