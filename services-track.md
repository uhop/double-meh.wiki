# Track

`io.track` deduplicates in-flight requests at the run level: concurrent identical reads share a single decoded envelope instead of each hitting the network and reparsing the body.

Sharing is limited to the safe, idempotent verbs, `GET` and `QUERY`, because one decoded envelope may only stand in for a request that could have been repeated. A `QUERY` is keyed by its body and the `Content-Type` you name too, so concurrent calls collapse per set of criteria and type rather than per URL; a body that cannot be hashed is never shared unless it states a [`variant`](key#saying-the-identity-yourself).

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

The shared request runs on the tracker's own signal, not any caller's. Aborting your `signal` detaches **only you** — your promise rejects with your `AbortError` (or `TimedOut`), while other waiters keep the request alive and get the response. The wire request aborts only when the **last** waiter leaves; a caller without a signal pins it to completion. A call made after that starts a request of its own, even in the same turn, so you can cancel a load and start it again at once. When the key was also handed over, by `io.adopt` or `io.track.fly`, the call waits for that answer instead.

```js
const mine = new AbortController();
const a = io.get('/report', null, {signal: mine.signal});
const b = io.get('/report'); // deduped onto the same request
mine.abort(); // a rejects; b still resolves with the response
```

A request that never answers would hold every call that shares it. To end it, set [`io.readTimeout`](Requests-and-options#end-a-request-that-goes-silent): the calls that share the request fail, and the next call starts afresh.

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
  When nothing adopts the key within `io.track.retainMs`, its request counts as lost: the next call
  of the key sends the request, and every waiter gets the answer. Until that call comes, the waiters
  stay pending. With `retainMs` at `0`, a reserved GET that the cache keeps waits with no limit.
  Version 1.3.2 and earlier leave the waiters pending for good.
- `io.track.flyByKey(key)` — same, addressed by a raw key from `io.makeKey`.
- `io.track.isFlying(target)` — the deferred if the key is currently in flight, else `undefined`.
- `io.track.isFlyingByKey(key)` — same, addressed by a raw key.
- `io.track.untaken()` — the keys of the hand-overs that no call has taken; see
  [Find a hand-over that no call took](#find-a-hand-over-that-no-call-took).

```js
io.track.fly('https://example.com/soon'); // register interest by target
const pending = io.track.isFlying('https://example.com/soon');
if (pending) await pending.promise;
```

## Relationship to `io.adopt`

`io.adopt(target, source)` fulfills a key from an externally issued response (a `Promise<Response>` or `Response`) instead of the network — it marks the key flying so a later real request does not also fire, and resolves all waiters through the pipeline. The response answers in place of the cache, every service under it (priority 50 and below: retry, bundle, mock), and the transport, as heya-io's hand-over did at its track. The request inspectors, the events, a service attached above the cache, decode, and the response inspectors see it as an ordinary call's answer, and a service above that sends again goes down the whole chain. A successful GET is saved to the cache in the background (when the cache is active and the request is cacheable). This is the basis of the **code-forward** handoff: a page can pre-register in-flight keys via `fly` and later feed their responses via `adopt`, so client hydration reuses server-issued data.

**A target can be a `Request`, a `URL`, a string, or an options object.** A `Request` contributes only its method, URL and `Accept` header, so `io.adopt(request, fetch(request))` cannot disagree with itself about the verb; the rest of a `Request` (`cache`, `mode`, `credentials`) is fetch's business and never reaches the key.

**A hand-over the cache will not keep is held for a late caller.** A GET's durable copy is the cache, so its entry clears when the response settles; every non-GET, and any GET the cache declines or cannot take because it is detached, is held in memory instead. A non-GET has no cache, so if the response lands with nobody waiting, the entry is kept until a caller takes it — one taker, then it is released — and discarded `io.track.retainMs` after it landed (60000 by default, `0` to disable). A caller that aborted before the response landed didn't take it. The window doesn't limit the response itself: a call joins a hand-over still on its way however long it takes. A second hand-over of the key replaces an answer still held. Holding writes nothing to storage and does not survive a navigation.

**Reserved keys are honored whatever the verb.** The GET-only rule in `optIn` governs _inferred_ sharing, where collapsing two `POST` calls the library happened to see together would be wrong. A key reserved by `fly` or adopted by `adopt` is an explicit claim about one request, so a later `io.post` / `io.put` / `io.query` on that exact key resolves from it. An unreserved non-GET is untouched: two concurrent `POST` calls stay two requests. The entry is consumed once — a second call on the same key goes to the network — and caching still follows HTTP, so a GET hand-over is saved and a `POST` one is only delivered.

```js
io.adopt('https://example.com/me', json({from: 'prelude'}));
const data = await io.get('https://example.com/me'); // no network — uses the adopted response
```

## Find a hand-over that no call took

> Version 1.3.2 and earlier don't have `io.track.untaken()`.

A hand-over helps only when a later call has the same [key](key). When the two differ, for example in the query string, the page still works, but it sends the request twice. `io.track.untaken()` returns the keys of the hand-overs that no call has taken, so a test of the page can find the difference:

```js
io.adopt('https://example.com/me?full=1', fetch('https://example.com/me?full=1'));
await io.get('https://example.com/me'); // sends its own request

io.track.untaken(); // ['GET https://example.com/me?full=1']
```

The list covers what `io.adopt` was given and what `io.track.fly` reserved, on its way or landed, whether the cache or memory keeps the answer. A key leaves the list in one of two ways:

- A call takes the hand-over. A call that streams, sets `decode`, passes `track: false`, or aborts before the response lands takes none.
- `io.track.retainMs` passes after the response landed, or after `fly` when no response came. Read the list within that time.

The [bundle](bundle) service hands over each part that no request asked for, so those parts are listed too.

To check a page from a browser test, read the list once the page has loaded:

```js
const keys = await page.evaluate(() => window.__doubleMeh.use(io => io.track.untaken()));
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
