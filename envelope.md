# Response envelope

Every `io.full.*` call resolves to an envelope: the parsed body plus the status, headers, and the raw `Response`. The same shape is mixed into thrown `BadStatus` errors, so a failed request is inspected exactly like a successful one.

```js
import io from 'double-meh';

const env = await io.full.get('https://api.example.com/users/1');
env.data; // parsed body
env.status; // 200
env.ok; // true
```

## Eager core

Four fields plus the raw response are set immediately:

- `data` — the decoded body (JSON parsed for `application/json` and `*+json` content types, else text; `undefined` for HEAD/OPTIONS, 204, or empty bodies). Malformed JSON throws `FailedIO` with the `SyntaxError` on `.cause`; the `decode` option forces another parse mode (see [Requests & options](Requests-and-options)).
- `status` — the numeric HTTP status.
- `ok` — the `Response.ok` boolean.
- `headers` — a plain header dict (lower-cased keys; `set-cookie` collected into an array).
- `response` — the untouched `Response` for anything not modelled here.

```js
const env = await io.full.get(url);
if (env.ok) console.log(env.status, env.headers['content-type'], env.data);
```

## Lazy header getters

The rest are lazy getters that parse a header on access, so you only pay for what you read:

- `etag` — the raw `ETag`, or `undefined`.
- `weak` — `true` when the ETag is weak (`W/"..."`).
- `lastModified` — a `Date` from `Last-Modified`, or `undefined`.
- `location` — `Location` resolved to an absolute URL against the response URL.
- `links` — parsed `Link` header as `{rel: url}`.
- `contentType` — the raw `Content-Type`, or `undefined`.
- `retryAfter` — `Retry-After` as a number of seconds, or a `Date`, or `undefined`.
- `serverTiming` — `Server-Timing` as an array of `{name, dur?, desc?}`.

```js
const env = await io.full.post('https://api.example.com/things', {name: 'Bob'});
env.status; // 201
env.location; // 'https://api.example.com/things/7' (resolved absolute)
env.etag; // '"v1"' or undefined
```

## Errors carry the envelope

Failures throw one of five classes exported as `io.IOError`, `io.FailedIO`, `io.TimedOut`, `io.BadStatus`, and `io.CacheFull` (also importable by name). `IOError` is the base — it extends `Error` and carries `.options`; every wrap preserves the original error on `.cause`.

- `IOError` — the base class; carries `.options`.
- `FailedIO` — an `IOError`; transport/network failure. Adds `.response` (a `Response`, or `undefined` when none arrived).
- `TimedOut` — a `FailedIO` whose message is `'Timed out'`; produced by the `timeout` option (milliseconds, implemented with `AbortSignal.timeout` composed with your `signal` via `AbortSignal.any`), by a retry attempt that waits past its `attemptTimeout` (see [Retry](services-retry#limit-each-attempt)), and by a request that receives nothing for its `readTimeout` (see [End a request that goes silent](Requests-and-options#end-a-request-that-goes-silent)).
- `BadStatus` — an `IOError` (not a `FailedIO`) thrown for a non-2xx response (unless `ignoreBadStatus`). It alone mixes in the full envelope shape — `.data`, `.status`, `.ok`, `.headers`, `.response`, and every lazy getter — so guard with `instanceof io.BadStatus` before reading them; `e.data` is the parsed body, typically `problem+json`, decoded by its `Content-Type` even when the call forced a `decode` mode such as `'blob'` or asked for a [stream](Concepts%3A-streaming#when-the-server-refuses). A body labeled JSON that doesn't parse, such as a gateway's page, is given as its text. **`e.problem`** is the parsed error envelope regardless of how the service labels it: `data` itself when the body decoded structured, else a JSON sniff of a string body (legacy services mislabel their envelopes), `undefined` when nothing parseable arrived. No schema is imposed — RFC 9457 is the blessed convention, not a requirement; XML and other legacy types plug in via `io.registerMime`, whose decode already runs on error bodies.

- `CacheFull` — an `IOError` thrown only by [`io.cache.save`](services-cache), when the store refused the entry: out of room, or past `io.cache.maxEntryBytes`. Carries `.key` and `.reason` (`'quota'` or `'too-large'`), with the backend's own error on `.cause`. Its `.name` is `'QuotaExceededError'` — the platform's name for the condition — while `instanceof io.CacheFull` still distinguishes it. A backend failing for any other cause propagates as itself, unwrapped. The implicit caching a request does never throws; that path reports on the `'cache-skip'` event instead.

User aborts are not errors of the library: they pass through as the platform `AbortError` — never wrapped, never retried. The named export `isAbort(error)` recognizes them (both `AbortError` and the `TimeoutError` of a raw `AbortSignal.timeout`).

```js
import {io, isAbort} from 'double-meh';

try {
  await io.get('https://api.example.com/missing', null, {timeout: 5000});
} catch (e) {
  if (e instanceof io.BadStatus) {
    e.status; // 404
    e.data; // the decoded body: parsed problem+json, or raw text from a legacy service
    e.problem; // the parsed error envelope either way, e.g. {title: 'Nope'} — undefined if unparseable
    e.problem?.title; // 'Nope'
  } else if (e instanceof io.TimedOut) {
    // took longer than 5s
  } else if (isAbort(e)) {
    // cancelled by your own signal
  }
}
```

Pass `ignoreBadStatus: true` to receive the envelope instead of a throw on non-2xx.

## See also

- [Core API](Core-API)
- [The fetch transport](transports-fetch)
- [Requests & options](Requests-and-options)
- [Request keys & URLs](key)
