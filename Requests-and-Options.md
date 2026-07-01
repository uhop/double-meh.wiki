# Requests & options

Every call is `verb(url, data?, options?)`. `url` is a string, a `URL`, or an options bag; `data` is
the query (reads) or body (writes); `options` is the override bag below. Args merge with a small deep
merge — scalars replace, `headers`/`query` merge per key, `url` is pinned to the 1st arg.

```js
await io.put(endpoint, body, {as: 'json', ifMatch: etag, retry: true});
```

## Body & content type

| Option | Meaning |
| --- | --- |
| `data` (2nd arg, writes) | request body. An object → JSON; a `string`/`Blob`/`File`/`FormData`/`ReadableStream` → sent as-is; `null` → JSON `null`. |
| `as` | Content-Type shorthand. Aliases resolve through the mutable **`io.mimeTypes`** registry (`json`, `ndjson`/`jsonl` → `application/x-ndjson`, `text`, `csv`, `form`, `octet`, `html`, `xml`, `merge-patch`, `json-patch`); a full media-type string (with `/`) passes through verbatim. An explicit `headers['content-type']` always wins. |

```js
io.mimeTypes.geojson = 'application/geo+json'; // register your own
await io.put(url, feature, {as: 'geojson'});
```

## Query (reads)

| Option | Meaning |
| --- | --- |
| `data` (2nd arg, reads) | query. An **object** → param bag; a **scalar** → raw query (`io.get(url, 123)` → `?123`); empty string / `null` / `undefined` → no query. |
| `query` | explicit query bag (use when the 2nd arg is a body, e.g. a POST with query params). |
| `fields`, `sort`, `expand` | `string[]` → comma-joined query params (`?fields=a,b`). |

See [keys & URLs](Keys-and-URLs) for URL building.

## Conditional writes & idempotency

| Option | Meaning |
| --- | --- |
| `ifMatch` | `If-Match` header (optimistic concurrency). |
| `ifNoneMatch` | `If-None-Match` header (`'*'` = create-only; an ETag = cache revalidation). |
| `idempotencyKey` | `true` → a generated UUID (stable across retries), or a string you supply → `Idempotency-Key` header. |
| `withEtag` | on `io.full.get`, hoist the response ETag onto the envelope. |

For read-modify-write with automatic 412 conflict-retry, use [io.update](Helpers).

## Response

| Option | Meaning |
| --- | --- |
| `stream` | `true` → the bare body is the raw `ReadableStream` (see [Streaming](Concepts-Streaming)). |
| `accept` | the `Accept` header (defaults to `application/json`). |
| `ignoreBadStatus` | do not throw on a non-2xx; the envelope is returned as-is. |

## Services (opt-in flags)

| Option | Meaning |
| --- | --- |
| `cache` | `true` / `{ttl}` / `false` — see [cache](Services-Cache). |
| `track` | `true` / `false` — override dedup (default GET-only); see [track](Services-Track). |
| `wait` | register interest without firing; a later real request resolves it (see [track](Services-Track)). |
| `retry`, `retries`, `initDelay` | see [retry](Services-Retry). |

## Transport & fetch

| Option | Meaning |
| --- | --- |
| `signal` | an `AbortSignal` to cancel the request. |
| `transport` | name of a registered transport (default: `fetch`). |
| `fetch` | a `RequestInit` sub-bag spread into the underlying `fetch()` — `{fetch: {credentials: 'include', mode: 'cors', redirect: 'manual', integrity, referrer, …}}`. double-meh's own `method`/`headers`/`body`/`signal` always win. See [fetch transport](Transports-Fetch). |

## See also

- [Core API](Core-API) · [Response envelope](Concepts-Response-Envelope) · [Streaming](Concepts-Streaming) · [keys & URLs](Keys-and-URLs)
