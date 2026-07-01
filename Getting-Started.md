# Getting started

`double-meh` is a zero-dependency, ESM-only HTTP I/O library that works in browsers and on the CLI
(Node · Bun · Deno).

## Install

```bash
npm i double-meh
```

It ships **ESM only**. Import it in an ES module or a `"type": "module"` package:

```js
import io from 'double-meh';
```

CommonJS consumers on modern Node (≥ 20.19 / ≥ 22.12) can `require()` it directly via
`require(esm)`; older CJS uses `await import('double-meh')`.

## Your first request

The default export `io` is everything. Bare verbs return the **parsed body**:

```js
const person = await io.get('https://api.example.com/people/42');
//    ^ already-parsed JSON (or text) — not a Response
```

Named exports are the same functions, if you prefer them:

```js
import {get, post, full, ios, stream} from 'double-meh';
```

## The four return modes

The method you call fixes what comes back — options never change the return _type_:

```js
await io.get(url);              // → parsed data (the 99% path)
await io.full.get(url);         // → the full envelope {data, status, ok, headers, response, ...}
await io.stream.get(url);       // → a Web ReadableStream (the raw body)
ios.put(url, {as: 'ndjson'});  // → a streaming {readable, writable, response} duplex
```

See [[Core API|io]] for the full return model and [[Streaming|Concepts:-Streaming]] for the last two.

## Reads and writes

`verb(url, data?, options?)` — for **reads** `data` is the query, for **writes** it is the body:

```js
await io.get('/search', {q: 'cats', page: 2});        // → /search?q=cats&page=2
await io.post('/things', {name: 'Bob'});              // JSON body {"name":"Bob"}
await io.put('/things/7', updated, {ifMatch: etag});  // conditional write
```

## Errors

A non-2xx response **throws**, and the error carries the same [[envelope|Concepts:-Response-envelope]] shape:

```js
try {
  await io.get('/missing');
} catch (error) {
  if (error instanceof io.BadStatus) {
    console.log(error.status, error.data); // e.g. 404 and the parsed problem+json
  }
}
```

## Next

- [[Core API|io]] · [[Requests & options|Requests-and-Options]] · [[Streaming|Concepts:-Streaming]]
- Recipes: [[Basics|Cookbook:-Basics]] and the rest of the [[cookbook|Cookbook:-Basics]] (sidebar).
