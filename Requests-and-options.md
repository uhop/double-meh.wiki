# Requests & options

Every call is `verb(url, data?, options?)`. `url` is a string, a `URL`, or an options bag; `data` is
the query (reads) or body (writes); `options` is the override bag below. Args merge with a small deep
merge — scalars replace, `headers`/`query` merge per key, `url` is pinned to the 1st arg.

```js
await io.put(endpoint, body, {as: 'json', ifMatch: etag, retry: true});
```

## Body & content type

| Option                   | Meaning                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `data` (2nd arg, writes) | request body. An object → JSON; a `string`/`Blob`/`File`/`FormData`/`URLSearchParams`/`ArrayBuffer`/`ReadableStream` → sent as-is; a `{readable, writable}` duplex streams its readable side; `null` → JSON `null`. On a DELETE the positional arg is still the query, but an explicit `options.data` is sent as the body (escape hatch for APIs like Elasticsearch).  |
| `as`                     | Content-Type shorthand — set only when a body exists. Aliases resolve through the mutable **`io.mimeTypes`** registry (`json`, `ndjson`/`jsonl` → `application/x-ndjson`, `text`, `csv`, `form`, `octet`, `html`, `xml`, `merge-patch`, `json-patch`); a full media-type string (with `/`) passes through verbatim. An explicit `headers['content-type']` always wins. |
| `headers`                | extra request headers: a plain dict (values may be `string` or `string[]`) or a platform `Headers` instance.                                                                                                                                                                                                                                                           |
| `compress`               | compress the request body and set `Content-Encoding`: an encoder name from `io.encoders` (`gzip`/`deflate` built in; `br`/`zstd` via the opt-in zlib module) or `true` for gzip. Bodyless requests ignore it — see [compression encoders](encoders).                                                                                                                   |

```js
io.mimeTypes.geojson = 'application/geo+json'; // register your own
await io.put(url, feature, {as: 'geojson'});
```

## Query (reads)

| Option                     | Meaning                                                                                                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `data` (2nd arg, reads)    | query. An **object** or a `URLSearchParams` → param bag; a **scalar** → raw query (`io.get(url, 123)` → `?123`); empty string / `null` / `undefined` → no query.                             |
| `query`                    | explicit query bag — an object or a `URLSearchParams` (use when the 2nd arg is a body, e.g. a POST with query params).                                                                       |
| `fields`, `sort`, `expand` | `string[]` → comma-joined query params (`?fields=a,b`).                                                                                                                                      |
| `page`                     | `{offset, limit}` or `{cursor}` → `?offset=40&limit=20` / `?cursor=…`. [io.paginate](helpers) follows pages for you.                                                                         |
| `bust`                     | `true` or a param name → appends a uniquifying query parameter (`io-bust=<value>` by default) to defeat intermediary caches. Busted requests are never stored in [io.cache](services-cache). |

See [keys & URLs](key) for URL building.

## Conditional writes & idempotency

| Option           | Meaning                                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| `ifMatch`        | `If-Match` header (optimistic concurrency).                                                           |
| `ifNoneMatch`    | `If-None-Match` header (`'*'` = create-only; an ETag = cache revalidation).                           |
| `idempotencyKey` | `true` → a generated UUID (stable across retries), or a string you supply → `Idempotency-Key` header. |

For read-modify-write with automatic 412 conflict-retry, use [io.update](helpers).

## Response

| Option               | Meaning                                                                                                                                                                                                                                                                                                         |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `stream`             | `true` → the bare body is the raw `ReadableStream` (see [Streaming](Concepts%3A-streaming)).                                                                                                                                                                                                                    |
| `accept`             | the `Accept` header (defaults to `application/json`).                                                                                                                                                                                                                                                           |
| `decode`             | force response parsing: `'json'` / `'text'` / `'blob'` / `'arrayBuffer'` / `'formData'`, or a function `(response, options) => any`.                                                                                                                                                                            |
| `onDownloadProgress` | `(info) => void`, `info = {loaded, total, lengthComputable}` — fires as response bytes arrive (buffered and streamed reads alike).                                                                                                                                                                              |
| `onUploadProgress`   | same shape — meters request-body bytes handed to the transport (post-compression, real wire only). Stream bodies fire per chunk; a buffered body gets one completion event when the response arrives (`fetch` has no granular upload progress for buffered sends); `FormData`/`URLSearchParams` report nothing. |
| `ignoreBadStatus`    | do not throw on a non-2xx; the envelope is returned as-is.                                                                                                                                                                                                                                                      |

Malformed JSON on a JSON content-type throws `FailedIO` (the `SyntaxError` on `.cause`, the response
attached); an **empty** body with a JSON content-type decodes to `undefined`.

## Services

Cache and track are **on by default for GETs** — the flags below opt out or tune them; they never
apply to other verbs.

| Option  | Meaning                                                                                                                                                                                                                                                   |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cache` | `false` opts out; `{ttl}` overrides `io.cache.defaultTtl` (5 min). GET-only, never for `stream: true` or `bust` requests — see [cache](services-cache).                                                                                                   |
| `track` | `false` opts out of dedup; `'wait'` registers interest without firing — a later real request resolves it (throws a `TypeError` on a non-GET). GET-only — `track: true` on a non-GET does nothing; streams are never tracked. See [track](services-track). |
| `retry` | `true` (defaults) / a number (max retries) / `{retries, initDelay, force, nextDelay, continueRetries}` — see [retry](services-retry).                                                                                                                     |
| `mock`  | `false` opts a request out of mocking — see [mock](services-mock).                                                                                                                                                                                        |

## Transport & fetch

| Option      | Meaning                                                                                                                                                                                                                                                                |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `signal`    | an `AbortSignal` to cancel the request. Aborts surface as the platform `AbortError` — never wrapped, never retried.                                                                                                                                                    |
| `timeout`   | milliseconds; on expiry the request rejects with `TimedOut` (composed with your `signal` via `AbortSignal.any`). See [Response envelope](envelope).                                                                                                                    |
| `transport` | name of a registered transport (default: `fetch`).                                                                                                                                                                                                                     |
| `fetch`     | a `RequestInit` sub-bag spread into the underlying `fetch()` — `{fetch: {credentials: 'include', mode: 'cors', redirect: 'manual', integrity, referrer, …}}`. double-meh's own `method`/`headers`/`body`/`signal` always win. See [fetch transport](transports-fetch). |

## Custom data

`meta` — a free-form `Record<string, unknown>` bag for your own per-request data; inspectors and
services see it on `options.meta`. The `Options` type has no index signature, so unknown top-level
keys are a type error.

## See also

- [Core API](Core-API) · [Response envelope](envelope) · [Streaming](Concepts%3A-streaming) · [keys & URLs](key)
