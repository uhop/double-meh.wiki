# Track

`io.track` deduplicates in-flight requests at the run level: concurrent identical reads share a single decoded envelope instead of each hitting the network and reparsing the body.

Sharing is limited to the safe, idempotent verbs, `GET` and `QUERY`, because one decoded envelope may only stand in for a request that could have been repeated. A `QUERY` is keyed by its body too, so concurrent calls collapse per set of criteria rather than per URL; a body that cannot be hashed is never shared unless it states a [`variant`](key#saying-the-identity-yourself).

```js
import io from 'double-meh';

const [a, b] = await Promise.all([
  io.get('https://example.com/dup'),
  io.get('https://example.com/dup')
]);
// one network call; a and b are the same decoded result
```

## Decoded-envelope dedup

The first caller of a key marks it in-flight and runs the request; later callers awaiting the same key receive the **same** resolved envelope — decoded once, not cloned and reparsed. Dedup is keyed by method + URL **+ representation** (the effective `Accept` — see [keys & URLs](key)), so concurrent GETs asking for different representations each get their own request rather than sharing one body.

```js
const [a, b] = await Promise.all([
  io.full.get('https://example.com/shared'),
  io.full.get('https://example.com/shared')
]);
a === b; // true — one envelope object, decoded at the run level
```

Tracking is GET-only, hard: `track: true` on a non-GET does nothing. Within GETs, `track: false` opts a request out, and `io.track.theDefault` — a boolean or a predicate `(options) => boolean`, default `options => !options.transport` — decides for requests that don't say. So GETs on a custom `transport` are not tracked unless they pass `track: true`.

## Cancellation is refcounted

The shared request runs on the tracker's own signal, not any caller's. Aborting your `signal` detaches **only you** — your promise rejects with your `AbortError` (or `TimedOut`), while other waiters keep the request alive and get the response. The wire request aborts only when the **last** waiter leaves; a caller without a signal pins it to completion.

```js
const mine = new AbortController();
const a = io.get('/report', null, {signal: mine.signal});
const b = io.get('/report'); // deduped onto the same request
mine.abort(); // a rejects; b still resolves with the response
```

## Skips streaming and custom decodes

`stream: true` requests are never deduped — each streaming caller gets its own response and body. A request with a `decode` override is not deduped either: the shared envelope is decoded once, with the leader's settings, so a custom decode must stay private. (The [cache](services-cache) is unaffected — it stores bytes, and every reader decodes its own copy.)

```js
await Promise.all([
  io.full.get('https://example.com/s', null, {stream: true}),
  io.full.get('https://example.com/s', null, {stream: true})
]); // two independent responses
```

## `track: 'wait'`

`track: 'wait'` registers interest in a key **without firing a request**. The returned promise stays pending until a later real request (or `io.adopt`) for the same key lands, then resolves every waiter with that result. `track: 'wait'` on a non-trackable request (a non-GET, or a stream) throws a `TypeError`.

```js
const waiter = io.get({url: 'https://example.com/w', track: 'wait'});
// nothing has been sent yet
const real = io.get('https://example.com/w'); // the real request fires
const [w, r] = await Promise.all([waiter, real]); // both resolve to the landed data
```

## `fly`, `flyByKey`, `isFlying`

These expose the in-flight registry directly:

- `io.track.fly(target)` — get (creating if needed) the deferred for a target, and mark the key
  as flying so no request of its own fires for it. Use it when the request is already under way
  somewhere else and its response will arrive by another route; `io.adopt` is what delivers it.
  A key reserved this way and never adopted leaves its waiters pending.
- `io.track.flyByKey(key)` — same, addressed by a raw key from `io.makeKey`.
- `io.track.isFlying(target)` — the deferred if the key is currently in flight, else `undefined`.

```js
io.track.fly('https://example.com/soon'); // register interest by target
const pending = io.track.isFlying('https://example.com/soon');
if (pending) await pending.promise;
```

## Relationship to `io.adopt`

`io.adopt(target, source)` fulfills a key from an externally issued response (a `Promise<Response>` or `Response`) instead of the network — it marks the key flying so a later real request does not also fire, runs the whole pipeline with that response as the first attempt's answer, and resolves all waiters. The request inspectors, the services, the events, and the response inspectors see it as they see an ordinary call: the cache stores a GET, and a service that sends again (a retry, an application's own) sends a real request. While the hand-over is pending, the services that stand for the network or for storage step aside: the mock and the bundler do not answer, and the cache does not look up. A later attempt of a request whose body the target does not carry (a `Request` target keeps no body) fails with `FailedIO` instead of going out empty. This is the basis of the **code-forward** handoff: a page can pre-register in-flight keys via `fly` and later feed their responses via `adopt`, so client hydration reuses server-issued data.

**A target can be a `Request`, a `URL`, a string, or an options object.** A `Request` contributes only its method, URL and `Accept` header, so `io.adopt(request, fetch(request))` cannot disagree with itself about the verb; the rest of a `Request` (`cache`, `mode`, `credentials`) is fetch's business and never reaches the key.

**A hand-over the cache will not keep is held for a late caller.** A GET's durable copy is the cache, so its entry clears when the response settles; every non-GET, and any GET the cache declines or cannot take because it is detached, is held in memory instead. A non-GET has no cache, so if the response lands with nobody waiting, the entry is kept until a caller takes it — one taker, then it is released — and discarded after `io.track.retainMs` (60000 by default, `0` to disable). Holding writes nothing to storage and does not survive a navigation.

**Reserved keys are honored whatever the verb.** The GET-only rule in `optIn` governs _inferred_ sharing, where collapsing two `POST` calls the library happened to see together would be wrong. A key reserved by `fly` or adopted by `adopt` is an explicit claim about one request, so a later `io.post` / `io.put` / `io.query` on that exact key resolves from it. An unreserved non-GET is untouched: two concurrent `POST` calls stay two requests. The entry is consumed once — a second call on the same key goes to the network — and caching still follows HTTP, so a GET hand-over is saved and a `POST` one is only delivered.

```js
io.adopt('https://example.com/me', json({from: 'prelude'}));
const data = await io.get('https://example.com/me'); // no network — uses the adopted response
```

## Attaching

The main entry attaches tracking for you. `io.track.attach()` / `io.track.detach()` toggle `io.track.active` and return `io`.

```js
io.track.detach(); // disable dedup
io.track.attach(); // re-enable
```

## See also

- [Core API](Core-API)
- [Cache](services-cache)
- [Retry](services-retry)
- [Mock](services-mock)
- [Streaming](Concepts%3A-streaming)
