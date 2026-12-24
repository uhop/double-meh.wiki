# Cookbook: Retries

The retry service re-issues failed requests with exponential backoff — but only when it is **safe** to do so. It is attached by default and off until a request asks for retries. A retryable failure is a network error, a `5xx`, a `429`, or, with `attemptTimeout`, an attempt still waiting for its response past the limit.

## Turn retries on

Set the `retry` option: `true` uses the configured default (`io.retry.retries`, 2), a number caps the extra attempts, and an object unlocks the full shape `{retries, initDelay, force, nextDelay, continueRetries, attemptTimeout}`.

```js
import io from 'double-meh';

// initial call + up to 3 retries
const data = await io.get('https://api.example.com/flaky', null, {retry: 3});

// same thing, object form
await io.get('https://api.example.com/flaky', null, {retry: {retries: 3}});

// defaults: up to io.retry.retries (2) retries
await io.get('https://api.example.com/flaky', null, {retry: true});
```

## Verb-aware safety

Retries only fire for requests that are safe to repeat. GET, HEAD, OPTIONS, PUT, and DELETE are always retried. A bare POST is **not** — a network blip could mean the first attempt already succeeded, so blindly resending risks a duplicate.

```js
// not retried: repeating a POST could create two resources
await io.post('https://api.example.com/orders', order, {retry: 3});
```

## Make a POST safely retryable

Give the server a way to deduplicate. `idempotencyKey: true` generates a UUID once and reuses it across every retry; a string uses your own key. (`ifNoneMatch: '*'` also unlocks retries for create-if-absent POSTs.)

```js
await io.post('https://api.example.com/orders', order, {
  retry: 3,
  idempotencyKey: true // one Idempotency-Key header, reused on each attempt
});
```

A PATCH becomes retryable with `ifMatch` or `as: 'merge-patch'`. To override the safety gate entirely, force it with `retry: {force: true}`; disable per request with `retry: false`.

## Honor Retry-After

When a `429` or `503` carries a `Retry-After` header, the service waits exactly that long — seconds or an HTTP date — instead of using its own backoff. Every pause, `Retry-After` included, is clamped to `io.retry.maxDelay` (default 30 s), so a hostile or misconfigured server cannot stall you for an hour.

```js
await io.get('https://api.example.com/rate-limited', null, {retry: 5});
// a 429 with `Retry-After: 2` pauses 2s before the next attempt
```

## Poll until done

`continueRetries(response, attempt, options)` decides from each response whether to go again. With `retries: 0` it is a pure polling loop — the predicate alone drives it; with a positive `retries` it is bounded by that count. (The predicate sees responses, not network errors — those still follow the `retries` count.)

```js
// re-issue the GET while the server answers 202 Accepted
const report = await io.get('https://api.example.com/reports/42', null, {
  retry: {retries: 0, initDelay: 1000, continueRetries: response => response.status === 202}
});
```

To follow a job whose `202` names a status URL of its own, and read its results at the end, use [`io.job`](helpers#iojoburl-data-options).

## A retried DELETE that 404s is a success

If a DELETE is retried and a later attempt returns `404`, the resource is already gone — the service reports `204 No Content` rather than surfacing the 404.

```js
const env = await io.full.delete('https://api.example.com/things/1', null, {retry: 3});
env.status; // 204 even if the retry saw a 404
```

## Tune the backoff

`initDelay` sets the first pause (default 100 ms; use `0` in tests). `nextDelay(delay, attempt, options)` computes each subsequent pause — the default doubles it, capped at 5 s. Both can be set per request inside the `retry` object or globally on `io.retry` (which also holds `retries` and `maxDelay`).

```js
await io.get(url, null, {retry: {retries: 4, initDelay: 250}});

io.retry.initDelay = 200;
io.retry.nextDelay = (delay, attempt) => Math.min(delay * 2, 10000) + Math.random() * 100;
```

Note: an aborted request is never retried — an abort (yours or a `timeout`) always surfaces immediately. A request whose body is a `ReadableStream` is never retried either — the stream cannot be replayed.

## Retry a stalled request

A stalled request ends at its `timeout` after one attempt. To retry the stall inside the same call, add `attemptTimeout`:

```js
// an attempt still waiting after 5 s is aborted and retried; the call ends at 12 s
await io.get('https://api.example.com/slow', null, {
  timeout: 12_000,
  retry: {retries: 2, attemptTimeout: 5_000}
});

// or once, for every retried request
io.retry.attemptTimeout = 5_000;
```

Pick the attempt limit above the slowest answer you accept, then make the call's `timeout` long enough for one more attempt after a full-length stall. The limit ends when the response arrives, so the body can take as long as it needs. For details, see [Retry](services-retry#limit-each-attempt). To end a request that goes silent at any point, see [`readTimeout`](Requests-and-options#end-a-request-that-goes-silent).

## See also

- [Basics](Cookbook%3A-basics)
- [Mocking](Cookbook%3A-mocking)
- [Requests & responses](Cookbook%3A-requests-and-responses)
- [Deduping & prefetch](Cookbook%3A-deduping-and-prefetch)
